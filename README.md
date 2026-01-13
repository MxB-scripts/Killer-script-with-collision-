local p = game.Players.LocalPlayer
local rs = game:GetService("RunService")
local uis = game:GetService("UserInputService")
local ts = game:GetService("TweenService") -- Добавлено для анимаций
local mouse = p:GetMouse()

local fly, flySpeed = false, 50
local tpEnabled, spinning, speedyEnabled = false, false, false
local bv, bg, bav, sound
local minimized = false

-- СОЗДАНИЕ КРАСИВОГО UI (MxB Hub)
local sg = Instance.new("ScreenGui", p.PlayerGui)
sg.Name = "MxB_Hub_Mobile"
sg.ResetOnSpawn = false

local frame = Instance.new("Frame", sg)
frame.Size = UDim2.new(0, 180, 0, 320)
-- Устанавливаем начальную позицию ниже экрана для анимации вылета
frame.Position = UDim2.new(0.5, -90, 1.5, 0) 
frame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
frame.BorderSizePixel = 0
frame.Active, frame.Draggable = true, true
frame.BackgroundTransparency = 1 -- Начальная прозрачность
Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 10)

-- Контейнер для плавного проявления содержимого
local mainGroup = Instance.new("CanvasGroup", frame)
mainGroup.Size = UDim2.new(1, 0, 1, 0)
mainGroup.BackgroundTransparency = 1
mainGroup.GroupTransparency = 1 -- Скрываем всё содержимое

-- Заголовок
local header = Instance.new("Frame", mainGroup)
header.Size = UDim2.new(1, 0, 0, 35)
header.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
header.BorderSizePixel = 0
local hc = Instance.new("UICorner", header)
hc.CornerRadius = UDim.new(0, 10)

local title = Instance.new("TextLabel", header)
title.Size = UDim2.new(1, -35, 1, 0)
title.Position = UDim2.new(0, 10, 0, 0)
title.Text = "MxB Hub Mobile"
title.TextColor3 = Color3.new(1, 1, 1)
title.Font = Enum.Font.GothamBold
title.TextSize = 14
title.TextXAlignment = Enum.TextXAlignment.Left
title.BackgroundTransparency = 1

local content = Instance.new("Frame", mainGroup)
content.Size = UDim2.new(1, 0, 1, -40)
content.Position = UDim2.new(0, 0, 0, 40)
content.BackgroundTransparency = 1

-- МУЗЫКА CHASE
sound = Instance.new("Sound", game.Workspace)
sound.SoundId = "rbxassetid://9045053195"
sound.Looped = true
sound.Volume = 2

local function createBtn(text, pos, color)
    local b = Instance.new("TextButton", content)
    b.Size, b.Position, b.Text = UDim2.new(0.9, 0, 0, 32), pos, text
    b.BackgroundColor3, b.TextColor3 = color, Color3.new(1, 1, 1)
    b.Font = Enum.Font.GothamSemibold
    b.TextSize = 12
    b.AutoButtonColor = true
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
    return b
end

local flyBtn = createBtn("FLY: OFF", UDim2.new(0.05, 0, 0, 0), Color3.fromRGB(150, 0, 0))
local tpBtn = createBtn("TAP TP: OFF", UDim2.new(0.05, 0, 0.12, 0), Color3.fromRGB(0, 80, 150))
local killBtn = createBtn("PKILLER: OFF", UDim2.new(0.05, 0, 0.24, 0), Color3.fromRGB(180, 80, 0))
local speedyBtn = createBtn("SPEEDY: OFF", UDim2.new(0.05, 0, 0.36, 0), Color3.fromRGB(0, 130, 0))
local feBtn = createBtn("ACTIVATE HUB", UDim2.new(0.05, 0, 0.48, 0), Color3.fromRGB(60, 60, 60))

local speedInput = Instance.new("TextBox", content)
speedInput.Size, speedInput.Position = UDim2.new(0.9, 0, 0, 30), UDim2.new(0.05, 0, 0.65, 0)
speedInput.Text, speedInput.PlaceholderText = "50", "Fly Speed"
speedInput.BackgroundColor3, speedInput.TextColor3 = Color3.fromRGB(40, 40, 40), Color3.new(1, 1, 1)
Instance.new("UICorner", speedInput)

-- [ЛОГИКА ФУНКЦИЙ]
tpBtn.MouseButton1Click:Connect(function()
    tpEnabled = not tpEnabled
    tpBtn.Text = tpEnabled and "TAP TP: ON" or "TAP TP: OFF"
    tpBtn.BackgroundColor3 = tpEnabled and Color3.fromRGB(0, 150, 255) or Color3.fromRGB(0, 80, 150)
end)

uis.InputBegan:Connect(function(i, g)
    if tpEnabled and not g and (i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch) then
        local char = p.Character
        if char and mouse.Hit then
            char:PivotTo(CFrame.new(mouse.Hit.Position + Vector3.new(0, 3, 0)))
            local hrp = char:FindFirstChild("HumanoidRootPart")
            if hrp then hrp.Velocity = Vector3.new(0,0,0) end
        end
    end
end)

speedyBtn.MouseButton1Click:Connect(function()
    speedyEnabled = not speedyEnabled
    speedyBtn.Text = speedyEnabled and "SPEEDY: ON" or "SPEEDY: OFF"
    speedyBtn.BackgroundColor3 = speedyEnabled and Color3.fromRGB(50, 255, 50) or Color3.fromRGB(0, 130, 0)
    if speedyEnabled then
        sound:Play()
        task.spawn(function()
            local curS = 1; local lt = tick()
            local char = p.Character
            local hrp = char:WaitForChild("HumanoidRootPart")
            local e1 = Instance.new("ParticleEmitter", hrp)
            e1.Texture = "rbxassetid://603417622"; e1.Rate = 0
            e1.Color = ColorSequence.new(Color3.fromRGB(255,165,0), Color3.fromRGB(0,200,255))
            while speedyEnabled do
                local hum = char:FindFirstChildOfClass("Humanoid")
                if hum and hum.MoveDirection.Magnitude > 0 then
                    if tick() - lt >= 2 then curS = curS * 2; lt = tick() end
                    hum.WalkSpeed = curS
                    e1.Rate = curS > 16 and curS/2 or 0
                else
                    curS = 1; lt = tick(); e1.Rate = 0; if hum then hum.WalkSpeed = 1 end
                end
                task.wait(0.1)
            end
            sound:Stop(); e1:Destroy(); if char:FindFirstChild("Humanoid") then char.Humanoid.WalkSpeed = 16 end
        end)
    else sound:Stop() end
end)

feBtn.MouseButton1Click:Connect(function()
    feBtn.Text = "LOADING..."
    pcall(function() loadstring(game:HttpGet("https://pastebin.com/raw/LgZwZ7ZB", true))() end)
    feBtn.Text = "HUB ACTIVE"
end)

local miniBtn = Instance.new("TextButton", header)
miniBtn.Size, miniBtn.Position = UDim2.new(0, 25, 0, 25), UDim2.new(1, -30, 0, 5)
miniBtn.Text, miniBtn.BackgroundColor3, miniBtn.TextColor3 = "-", Color3.fromRGB(50, 50, 50), Color3.new(1, 1, 1)
Instance.new("UICorner", miniBtn)

miniBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    content.Visible = not minimized
    frame:TweenSize(minimized and UDim2.new(0, 180, 0, 35) or UDim2.new(0, 180, 0, 320), "Out", "Quart", 0.3, true)
    miniBtn.Text = minimized and "+" or "-"
end)

speedInput.FocusLost:Connect(function() flySpeed = tonumber(speedInput.Text) or 50 end)
flyBtn.MouseButton1Click:Connect(function()
    fly = not fly
    flyBtn.Text = fly and "FLY: ON" or "FLY: OFF"
    local char = p.Character
    if fly and char then
        char.Humanoid.PlatformStand = true
        bg = Instance.new("BodyGyro", char.HumanoidRootPart); bg.MaxTorque = Vector3.new(9e9,9e9,9e9)
        bv = Instance.new("BodyVelocity", char.HumanoidRootPart); bv.MaxForce = Vector3.new(9e9,9e9,9e9)
        task.spawn(function()
            while fly do
                bg.CFrame = workspace.CurrentCamera.CFrame
                bv.Velocity = char.Humanoid.MoveDirection.Magnitude > 0 and workspace.CurrentCamera.CFrame.LookVector * flySpeed or Vector3.new(0,0.1,0)
                rs.RenderStepped:Wait()
            end
            bg:Destroy(); bv:Destroy(); char.Humanoid.PlatformStand = false
        end)
    end
end)

killBtn.MouseButton1Click:Connect(function()
    spinning = not spinning
    killBtn.Text = spinning and "PKILLER: ON" or "PKILLER: OFF"
    local root = p.Character:FindFirstChild("HumanoidRootPart")
    if spinning and root then
        bav = Instance.new("BodyAngularVelocity", root); bav.MaxTorque, bav.AngularVelocity = Vector3.new(0, 9e9, 0), Vector3.new(0, 10000, 0)
    elseif bav then bav:Destroy() end
end)

-- ==========================================
-- АНИМАЦИЯ ПОЯВЛЕНИЯ
-- ==========================================
local function StartIntro()
    -- Настройка параметров анимации
    local tweenInfoMove = TweenInfo.new(1.0, Enum.EasingStyle.Elastic, Enum.EasingDirection.Out)
    local tweenInfoFade = TweenInfo.new(0.7, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
    
    -- Анимируем позицию и прозрачность
    ts:Create(frame, tweenInfoMove, {Position = UDim2.new(0.5, -90, 0.2, 0)}):Play()
    ts:Create(frame, tweenInfoFade, {BackgroundTransparency = 0}):Play()
    ts:Create(mainGroup, tweenInfoFade, {GroupTransparency = 0}):Play()
end

-- Запуск появления через маленькую задержку
task.wait(0.2)
StartIntro()

