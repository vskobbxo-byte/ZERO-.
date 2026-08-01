-- [[ AUNG HUB - MM2 Edition (Fixed Lobby & Smooth Farm) ]] --
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")

local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "Aung Hub | MM2",
   LoadingTitle = "Aung Hub Loading...",
   LoadingSubtitle = "by Aung",
   ConfigurationSaving = { Enabled = false },
   KeySystem = false
})

-- ==========================================
-- 0. ระบบเสียงสวิตช์
-- ==========================================
local SoundLibrary = {
   ["1. เปิดเสียง (เสียงติ๊กๆ)"] = {id = "rbxassetid://6895079853", length = 0.3, enabled = true},
   ["2. ปิดเสียง (ไม่มีเสียง)"] = {id = "", length = 0, enabled = false}
}

local SelectedKey = "1. เปิดเสียง (เสียงติ๊กๆ)"
local CurrentSoundData = SoundLibrary[SelectedKey]

local function PlayPreviewSound()
   if not CurrentSoundData.enabled then return end
   task.spawn(function()
      for i = 1, 3 do
         local sound = Instance.new("Sound")
         sound.SoundId = CurrentSoundData.id
         sound.Volume = 2
         sound.Parent = workspace
         sound:Play()
         sound.Ended:Connect(function() sound:Destroy() end)
         task.wait(CurrentSoundData.length + 0.2)
      end
   end)
end

local function PlayToggleSoundWithDelay(callback)
   task.spawn(function()
      if CurrentSoundData.enabled then
         local sound = Instance.new("Sound")
         sound.SoundId = CurrentSoundData.id
         sound.Volume = 2
         sound.Parent = workspace
         sound:Play()
         
         local duration = CurrentSoundData.length
         local elapsed = 0
         while elapsed < duration do
            elapsed = elapsed + task.wait()
         end
         sound:Destroy()
      end
      if callback then callback() end
   end)
end

-- ==========================================
-- ตัวแปร Global & Data State
-- ==========================================
local DEFAULT_SPEED = 17
local _G = {
    Radar = false,
    LockM = false,
    LockS = false,
    AutoGunLoop = false,
    Invis = false,
    CurrentSpeed = DEFAULT_SPEED,
    SpeedEnabled = false,
    
    -- ระบบฟาร์มเงิน
    AutoFarm = false,
    FarmMode = "ปลอดภัย (Safe Mode)", -- "ปลอดภัย (Safe Mode)" หรือ "เร็ว / เสี่ยงแบน (Risky Mode)"
    GunPickDelay = 0.2,
    
    ESPColorM = Color3.fromRGB(255, 0, 0),
    ESPColorS = Color3.fromRGB(0, 191, 255),
    ESPColorI = Color3.fromRGB(50, 205, 50)
}

-- ==========================================
-- 1. แท็บ Play (ฟังก์ชันหลัก & ระบบฟาร์ม)
-- ==========================================
local PlayTab = Window:CreateTab("Play (ฟังก์ชันหลัก)", 4483362458)

PlayTab:CreateToggle({
   Name = "เปิด/ปิด ระบบฟาร์มเงินอัตโนมัติ (Auto Farm)",
   CurrentValue = false,
   Flag = "AutoFarm_Toggle",
   Callback = function(Value)
      PlayToggleSoundWithDelay(function() _G.AutoFarm = Value end)
   end,
})

PlayTab:CreateToggle({
   Name = "มองทะลุ+ (ESP แยกสี)",
   CurrentValue = false,
   Flag = "ESP_Toggle",
   Callback = function(Value)
      PlayToggleSoundWithDelay(function() _G.Radar = Value end)
   end,
})

local LockMToggle, LockSToggle

LockMToggle = PlayTab:CreateToggle({
   Name = "ล็อคเป้าฆาตกร (Murderer)",
   CurrentValue = false,
   Flag = "LockM_Toggle",
   Callback = function(Value)
      PlayToggleSoundWithDelay(function()
         _G.LockM = Value
         if Value and LockSToggle then LockSToggle:Set(false) end
      end)
   end,
})

LockSToggle = PlayTab:CreateToggle({
   Name = "ล็อคเป้านายอำเภอ (Sheriff)",
   CurrentValue = false,
   Flag = "LockS_Toggle",
   Callback = function(Value)
      PlayToggleSoundWithDelay(function()
         _G.LockS = Value
         if Value and LockMToggle then LockMToggle:Set(false) end
      end)
   end,
})

PlayTab:CreateToggle({
   Name = "ระบบเฝ้าเก็บปืนอัตโนมัติ (นายอำเภอตาย -> วาร์ปเก็บ)",
   CurrentValue = false,
   Flag = "AutoGunLoop_Toggle",
   Callback = function(Value)
      PlayToggleSoundWithDelay(function() _G.AutoGunLoop = Value end)
   end,
})

PlayTab:CreateToggle({
   Name = "ร่างวิญญาณ (ล่องหน)",
   CurrentValue = false,
   Flag = "Invis_Toggle",
   Callback = function(Value)
      PlayToggleSoundWithDelay(function() _G.Invis = Value end)
   end,
})

PlayTab:CreateInput({
   Name = "กำหนดความเร็ว (WalkSpeed)",
   PlaceholderText = "พิมพ์ 17 - 100",
   RemoveTextAfterFocusLost = false,
   Callback = function(Text)
      local num = tonumber(Text)
      if num then
         _G.CurrentSpeed = math.clamp(num, 17, 100)
         _G.SpeedEnabled = true
      end
   end,
})

PlayTab:CreateButton({
   Name = "รีเซ็ตความเร็วกลับค่าเดิม (Speed 17)",
   Callback = function()
      PlayToggleSoundWithDelay(function()
         _G.CurrentSpeed = DEFAULT_SPEED
         _G.SpeedEnabled = false
         if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
            LocalPlayer.Character.Humanoid.WalkSpeed = DEFAULT_SPEED
         end
      end)
   end,
})

-- ==========================================
-- 2. แท็บตั้งค่า (Settings Tab)
-- ==========================================
local SettingsTab = Window:CreateTab("ตั้งค่า", 4483362458)

SettingsTab:CreateDropdown({
   Name = "เลือกโหมดฟาร์มเงิน",
   Options = {"ปลอดภัย (Safe Mode)", "เร็ว / เสี่ยงแบน (Risky Mode)"},
   CurrentOption = {"ปลอดภัย (Safe Mode)"},
   MultipleOptions = false,
   Flag = "FarmMode_Dropdown",
   Callback = function(Option)
      local choice = type(Option) == "table" and Option[1] or Option
      _G.FarmMode = choice
   end,
})

SettingsTab:CreateDropdown({
   Name = "ปรับความเร็วดีเลย์วาร์ปเก็บปืน",
   Options = {"0.1 วินาที (เร็วสุด)", "0.2 วินาที (แนะนำ)", "0.4 วินาที (ปานกลาง)", "0.8 วินาที (ปลอดภัยสูงสุด)"},
   CurrentOption = {"0.2 วินาที (แนะนำ)"},
   MultipleOptions = false,
   Flag = "GunDelay_Dropdown",
   Callback = function(Option)
      local choice = type(Option) == "table" and Option[1] or Option
      if choice == "0.1 วินาที (เร็วสุด)" then _G.GunPickDelay = 0.1
      elseif choice == "0.2 วินาที (แนะนำ)" then _G.GunPickDelay = 0.2
      elseif choice == "0.4 วินาที (ปานกลาง)" then _G.GunPickDelay = 0.4
      elseif choice == "0.8 วินาที (ปลอดภัยสูงสุด)" then _G.GunPickDelay = 0.8 end
   end,
})

SettingsTab:CreateDropdown({
   Name = "ระบบเสียงสวิตช์",
   Options = {"1. เปิดเสียง (เสียงติ๊กๆ)", "2. ปิดเสียง (ไม่มีเสียง)"},
   CurrentOption = {"1. เปิดเสียง (เสียงติ๊กๆ)"},
   MultipleOptions = false,
   Flag = "SwitchSound_Dropdown",
   Callback = function(Option)
      local choice = type(Option) == "table" and Option[1] or Option
      if SoundLibrary[choice] then
         SelectedKey = choice
         CurrentSoundData = SoundLibrary[choice]
      end
   end,
})

SettingsTab:CreateButton({
   Name = "กดทดลองฟังเสียง (ตึ๊กๆๆ 3 ครั้ง)",
   Callback = function() PlayPreviewSound() end,
})

SettingsTab:CreateDropdown({
   Name = "สี ESP ฆาตกร (Murderer)",
   Options = {"แดงสด (Default)", "ส้มเพลิง", "ส้มทอง"},
   CurrentOption = {"แดงสด (Default)"},
   MultipleOptions = false,
   Flag = "ESPColorM_Dropdown",
   Callback = function(Option)
      local choice = type(Option) == "table" and Option[1] or Option
      if choice == "แดงสด (Default)" then _G.ESPColorM = Color3.fromRGB(255, 0, 0)
      elseif choice == "ส้มเพลิง" then _G.ESPColorM = Color3.fromRGB(255, 69, 0)
      elseif choice == "ส้มทอง" then _G.ESPColorM = Color3.fromRGB(255, 140, 0) end
   end,
})

SettingsTab:CreateDropdown({
   Name = "สี ESP นายอำเภอ (Sheriff)",
   Options = {"ฟ้าสด (Default)", "น้ำเงินเข้ม", "ม่วงเรืองแสง"},
   CurrentOption = {"ฟ้าสด (Default)"},
   MultipleOptions = false,
   Flag = "ESPColorS_Dropdown",
   Callback = function(Option)
      local choice = type(Option) == "table" and Option[1] or Option
      if choice == "ฟ้าสด (Default)" then _G.ESPColorS = Color3.fromRGB(0, 191, 255)
      elseif choice == "น้ำเงินเข้ม" then _G.ESPColorS = Color3.fromRGB(0, 0, 255)
      elseif choice == "ม่วงเรืองแสง" then _G.ESPColorS = Color3.fromRGB(138, 43, 226) end
   end,
})

SettingsTab:CreateDropdown({
   Name = "สี ESP ผู้บริสุทธิ์ (Innocent)",
   Options = {"เขียวธรรมชาติ (Default)", "ทองหรูหรา", "ขาวสว่าง"},
   CurrentOption = {"เขียวธรรมชาติ (Default)"},
   MultipleOptions = false,
   Flag = "ESPColorI_Dropdown",
   Callback = function(Option)
      local choice = type(Option) == "table" and Option[1] or Option
      if choice == "เขียวธรรมชาติ (Default)" then _G.ESPColorI = Color3.fromRGB(50, 205, 50)
      elseif choice == "ทองหรูหรา" then _G.ESPColorI = Color3.fromRGB(255, 215, 0)
      elseif choice == "ขาวสว่าง" then _G.ESPColorI = Color3.fromRGB(245, 245, 245) end
   end,
})

SettingsTab:CreateButton({
   Name = "ปิดและลบสคริปต์ออก (Unload Aung Hub)",
   Callback = function()
      for _, p in pairs(Players:GetPlayers()) do
         if p.Character and p.Character:FindFirstChild("AungHub_ESP") then
            p.Character.AungHub_ESP:Destroy()
         end
      end
      if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
         LocalPlayer.Character.Humanoid.WalkSpeed = 16
      end
      Rayfield:Destroy()
   end,
})

-- ==========================================
-- ระบบเคลื่อนไหว & ตรวจสอบสถานะการเล่น
-- ==========================================
local currentTween = nil
local isGameStarted = false
local countdownDone = false

local function stopMovement()
    if currentTween then
        currentTween:Cancel()
        currentTween = nil
    end
end

-- ฟังก์ชันบินเนียนแบบสมูท (ไม่ทะลุกำแพง)
local function smoothMoveTo(targetPos, speed)
    local char = LocalPlayer.Character
    if not char or not char:FindFirstChild("HumanoidRootPart") then return end
    local root = char.HumanoidRootPart
    
    stopMovement()
    local distance = (root.Position - targetPos).Magnitude
    local travelTime = distance / (speed or 22)
    
    local info = TweenInfo.new(travelTime, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut)
    currentTween = TweenService:Create(root, info, {CFrame = CFrame.new(targetPos, targetPos + Vector3.new(1,0,1))})
    currentTween:Play()
end

-- ระบบเปิด/ปิด การทะลุกำแพง (No Clip)
local noclipConnection = nil
local function setNoclip(enabled)
    if enabled then
        if not noclipConnection then
            noclipConnection = RunService.Stepped:Connect(function()
                if LocalPlayer.Character then
                    for _, part in pairs(LocalPlayer.Character:GetDescendants()) do
                        if part:IsA("BasePart") then
                            part.CanCollide = false
                        end
                    end
                end
            end)
        end
    else
        if noclipConnection then
            noclipConnection:Disconnect()
            noclipConnection = nil
        end
    end
end

-- เช็คว่าอยู่ในแมพเล่นจริง หรืออยู่ในล็อบบี้
local function isInGameMap()
    local coinContainer = workspace:FindFirstChild("CoinContainer", true)
    local normalMap = workspace:FindFirstChild("Normal", true)
    return (coinContainer ~= nil or normalMap ~= nil)
end

-- ==========================================
-- โค้ดระบบหลัก & อัลกอริทึมฟาร์มเงินอัตโนมัติ
-- ==========================================
local isPickingGun = false

local function getMurderer()
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character then
            if p.Character:FindFirstChild("Knife") or (p.Backpack and p.Backpack:FindFirstChild("Knife")) then
                return p
            end
        end
    end
    return nil
end

local function getMyRole()
    local char = LocalPlayer.Character
    if not char then return "Innocent" end
    if char:FindFirstChild("Knife") or (LocalPlayer.Backpack and LocalPlayer.Backpack:FindFirstChild("Knife")) then
        return "Murderer"
    elseif char:FindFirstChild("Gun") or (LocalPlayer.Backpack and LocalPlayer.Backpack:FindFirstChild("Gun")) then
        return "Sheriff"
    end
    return "Innocent"
end

-- ตัวจัดการนับถอยหลัง 10 วินาทีเมื่อเข้าแมพ
task.spawn(function()
    while task.wait(1) do
        if _G.AutoFarm then
            if isInGameMap() then
                if not isGameStarted then
                    isGameStarted = true
                    countdownDone = false
                    -- นับถอยหลัง 1-10 ก่อนเริ่มฟาร์ม
                    task.wait(10)
                    countdownDone = true
                end
            else
                -- ถ้าอยู่ในล็อบบี้ หรือตาย -> รีเซ็ตระบบทันที
                isGameStarted = false
                countdownDone = false
                stopMovement()
                setNoclip(false)
            end
        else
            stopMovement()
            setNoclip(false)
        end
    end
end)

task.spawn(function()
    while task.wait(0.1) do
        pcall(function()
            local char = LocalPlayer.Character
            if char and char:FindFirstChild("Humanoid") and char.Humanoid.Health > 0 then
                local root = char.HumanoidRootPart
                local role = getMyRole()
                
                -- WalkSpeed
                if _G.SpeedEnabled then
                    char.Humanoid.WalkSpeed = _G.CurrentSpeed
                else
                    char.Humanoid.WalkSpeed = DEFAULT_SPEED
                end

                -- ==========================================
                -- ระบบฟาร์มเงิน (Auto Farm Logic)
                -- ==========================================
                if _G.AutoFarm and isInGameMap() and countdownDone then
                    
                    -- เปิดล่องหนอัตโนมัติทั้ง 2 โหมดเมื่อเริ่มฟาร์ม
                    for _, v in pairs(char:GetDescendants()) do
                        if v:IsA("BasePart") or v:IsA("Decal") then
                            v.Transparency = 1
                        end
                    end

                    local murderer = getMurderer()

                    if _G.FarmMode == "เร็ว / เสี่ยงแบน (Risky Mode)" then
                        -- โหมดแฮกเกอร์: ทะลุกำแพงตลอดเวลา
                        setNoclip(true)
                        
                        if role == "Murderer" then
                            for _, p in pairs(Players:GetPlayers()) do
                                if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                                    if p.Character.Humanoid.Health > 0 then
                                        root.CFrame = p.Character.HumanoidRootPart.CFrame * CFrame.new(0, 0, 2)
                                        task.wait(0.2)
                                    end
                                end
                            end
                        elseif role == "Sheriff" and murderer and murderer.Character and murderer.Character:FindFirstChild("HumanoidRootPart") then
                            root.CFrame = murderer.Character.HumanoidRootPart.CFrame * CFrame.new(0, 0, 4)
                        else
                            local coinContainer = workspace:FindFirstChild("CoinContainer", true)
                            if coinContainer then
                                for _, coin in pairs(coinContainer:GetChildren()) do
                                    local coinPart = coin:IsA("BasePart") and coin or coin:FindFirstChildWhichIsA("BasePart")
                                    if coinPart then
                                        root.CFrame = coinPart.CFrame
                                        break
                                    end
                                end
                            end
                        end

                    else
                        -- โหมดปลอดภัย (Safe Mode): ไม่ทะลุกำแพง / บินสมูทเหมือนคนเล่นจริง
                        setNoclip(false)
                        
                        if role == "Murderer" then
                            char.Humanoid.Health = 0 -- จบเกมอย่างปลอดภัย
                        else
                            local distToMurderer = murderer and murderer.Character and murderer.Character:FindFirstChild("HumanoidRootPart") and (root.Position - murderer.Character.HumanoidRootPart.Position).Magnitude or 999
                            
                            -- ถ้าฆาตกรเข้าใกล้เกิน 18 Studs -> บินหลบออกห่าง
                            if distToMurderer < 18 and murderer and murderer.Character:FindFirstChild("HumanoidRootPart") then
                                stopMovement()
                                local runAwayPos = root.Position + ((root.Position - murderer.Character.HumanoidRootPart.Position).Unit * 15)
                                smoothMoveTo(runAwayPos, 25)
                            else
                                local coinContainer = workspace:FindFirstChild("CoinContainer", true)
                                local targetCoin = nil
                                if coinContainer then
                                    for _, coin in pairs(coinContainer:GetChildren()) do
                                        local coinPart = coin:IsA("BasePart") and coin or coin:FindFirstChildWhichIsA("BasePart")
                                        if coinPart then
                                            targetCoin = coinPart
                                            break
                                        end
                                    end
                                end

                                if targetCoin then
                                    -- บินสมูทไปเก็บเหรียญตามทางปกติ
                                    smoothMoveTo(targetCoin.Position, 22)
                                end
                            end
                        end
                    end

                else
                    -- ถ้าระบบไม่ได้ฟาร์ม หรืออยู่ในล็อบบี้ -> คืนค่าการล่องหนตามที่ตั้งค่าไว้
                    setNoclip(false)
                    for _, v in pairs(char:GetDescendants()) do
                        if v:IsA("BasePart") or v:IsA("Decal") then
                            v.Transparency = _G.Invis and 1 or (v.Name == "HumanoidRootPart" and 1 or 0)
                        end
                    end
                end

                -- ==========================================
                -- ระบบเฝ้าเก็บปืนอัตโนมัติ (เมื่อปืนตก)
                -- ==========================================
if _G.AutoGunLoop and not char:FindFirstChild("Gun") and not LocalPlayer.Backpack:FindFirstChild("Gun") then
                    local gun = workspace:FindFirstChild("Gun Drop", true) or workspace:FindFirstChild("Gun", true)
                    if gun and not is Picking Gun then
                        is Picking Gun = true
                        local old Pos = root.CFrame
                        local target Pos = (gun:IsA("Base Part") and gun.CFrame) or gun:FindFirstChildWhichIsA("Base Part", true).CF rame
                        root.CFrame = target Pos
                        task.wait(_G.GunPickDelay)
                        root.CFrame = oldPos
                        task.wait(0.5)
                        is Picking Gun = false
                    end
                end
 
                -- ESP & ล็อคเป้า
                for _, p in pairs(Players:GetPlayers()) do
                    if p ~= Local Player and p.Character and p.Character:FindFirstChild("Humanoid RootPart") then
                        local isM = p.Character:FindFirstChild("Knife") or (p.Backpack and p.Backpack:FindFirstChild("Knife"))
                        local is S = p.Character:FindFirstChild("Gun") or (p.Backpack and p.Backpack:FindFirstChild("Gun"))
                        
                        local high = p.Character:FindFirstChild("AungHub_ESP") or Instance.new("Highlight", p.Character)
                        high.Name = "AungHub_ESP"
                        high.Enabled = _G.Radar
                        if _G.Radar then
                            high.FillColor = isM and _G.ESPColorM or (isS and _G.ESPColorS or _G.ESPColorI)
                        end
 
                        if (_G.LockM and isM) or (_G.LockS and isS) then
                            Camera.CFrame = CFrame.new(Camera.CFrame.Position, p.Character.HumanoidRootPart.Position)
                        end
                    end
                end
            end
        end)
    end
end)                
