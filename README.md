-- =============================================
-- ZACK V1 - Menú Sidebar + Hitbox con Slider + Auto Shoot Avanzado
-- =============================================

local player = game.Players.LocalPlayer
local camera = workspace.CurrentCamera
local runService = game:GetService("RunService")
local uis = game:GetService("UserInputService")

local chamsEnabled = false
local hitboxEnabled = false
local hitboxSize = 15
local silentAimEnabled = false
local autoShootEnabled = false

local highlights = {}

-- =============== GUI ===============
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = player:WaitForChild("PlayerGui")

-- Botón Z Cuadrado pequeño movible
local OpenButton = Instance.new("TextButton")
OpenButton.Size = UDim2.new(0, 58, 0, 58)
OpenButton.Position = UDim2.new(0, 25, 0.4, 0)
OpenButton.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
OpenButton.Text = "Z"
OpenButton.TextColor3 = Color3.new(1,1,1)
OpenButton.TextScaled = true
OpenButton.Font = Enum.Font.GothamBold
OpenButton.Parent = ScreenGui

Instance.new("UICorner", OpenButton).CornerRadius = UDim.new(0, 10)
Instance.new("UIStroke", OpenButton).Thickness = 4

-- Movible Botón
local draggingBtn = false
local dragStartBtn, startPosBtn
OpenButton.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        draggingBtn = true
        dragStartBtn = input.Position
        startPosBtn = OpenButton.Position
    end
end)
OpenButton.InputEnded:Connect(function() draggingBtn = false end)
uis.InputChanged:Connect(function(input)
    if draggingBtn and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStartBtn
        OpenButton.Position = UDim2.new(startPosBtn.X.Scale, startPosBtn.X.Offset + delta.X, startPosBtn.Y.Scale, startPosBtn.Y.Offset + delta.Y)
    end
end)

-- Menú Principal
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0.42, 0, 0.72, 0)
MainFrame.Position = UDim2.new(0.29, 0, 0.14, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
MainFrame.Visible = false
MainFrame.Parent = ScreenGui

Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 12)
Instance.new("UIStroke", MainFrame).Thickness = 4

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1,0,0.09,0)
Title.BackgroundColor3 = Color3.fromRGB(160, 0, 0)
Title.Text = "ZACK V1"
Title.TextColor3 = Color3.new(1,1,1)
Title.TextScaled = true
Title.Font = Enum.Font.GothamBlack
Title.Parent = MainFrame
Instance.new("UICorner", Title).CornerRadius = UDim.new(0,10)

-- Menú movible
local dragging, dragStart, startPos = false
Title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = MainFrame.Position
    end
end)
Title.InputEnded:Connect(function() dragging = false end)
uis.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStart
        MainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

-- Sidebar
local Sidebar = Instance.new("Frame")
Sidebar.Size = UDim2.new(0.36, 0, 0.8, 0)
Sidebar.Position = UDim2.new(0.02, 0, 0.1, 0)
Sidebar.BackgroundTransparency = 1
Sidebar.Parent = MainFrame

local sidebarList = Instance.new("UIListLayout")
sidebarList.Padding = UDim.new(0, 6)
sidebarList.SortOrder = Enum.SortOrder.LayoutOrder
sidebarList.Parent = Sidebar

local buttons = {}
local function createSidebarBtn(text)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1,0,0,50)
    btn.BackgroundColor3 = Color3.fromRGB(35,35,35)
    btn.Text = text
    btn.TextColor3 = Color3.new(1,1,1)
    btn.TextScaled = true
    btn.Font = Enum.Font.GothamSemibold
    btn.Parent = Sidebar
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0,8)
    return btn
end

buttons.Esp = createSidebarBtn("Esp")
buttons.Aim = createSidebarBtn("Aim")
buttons.Hitbox = createSidebarBtn("Hitbox")
buttons.Visuals = createSidebarBtn("Visuals")

-- Contenido
local Content = Instance.new("Frame")
Content.Size = UDim2.new(0.58, 0, 0.8, 0)
Content.Position = UDim2.new(0.39, 0, 0.1, 0)
Content.BackgroundTransparency = 1
Content.Parent = MainFrame

local function clearContent()
    for _, v in pairs(Content:GetChildren()) do v:Destroy() end
end

local function showEspTab()
    clearContent()
    local toggle = Instance.new("TextButton")
    toggle.Size = UDim2.new(1,0,0,60)
    toggle.BackgroundColor3 = chamsEnabled and Color3.fromRGB(0,200,0) or Color3.fromRGB(200,0,0)
    toggle.Text = "Chams Arcoíris : " .. (chamsEnabled and "ON" or "OFF")
    toggle.TextColor3 = Color3.new(1,1,1)
    toggle.TextScaled = true
    toggle.Parent = Content
    Instance.new("UICorner", toggle).CornerRadius = UDim.new(0,10)

    toggle.MouseButton1Click:Connect(function()
        chamsEnabled = not chamsEnabled
        toggle.BackgroundColor3 = chamsEnabled and Color3.fromRGB(0,200,0) or Color3.fromRGB(200,0,0)
        toggle.Text = "Chams Arcoíris : " .. (chamsEnabled and "ON" or "OFF")
    end)
end

local function showHitboxTab()
    clearContent()

    local toggle = Instance.new("TextButton")
    toggle.Size = UDim2.new(1,0,0,60)
    toggle.BackgroundColor3 = hitboxEnabled and Color3.fromRGB(0,200,0) or Color3.fromRGB(200,0,0)
    toggle.Text = "Hitbox Expander : " .. (hitboxEnabled and "ON" or "OFF")
    toggle.TextColor3 = Color3.new(1,1,1)
    toggle.TextScaled = true
    toggle.Parent = Content
    Instance.new("UICorner", toggle).CornerRadius = UDim.new(0,10)

    toggle.MouseButton1Click:Connect(function()
        hitboxEnabled = not hitboxEnabled
        toggle.BackgroundColor3 = hitboxEnabled and Color3.fromRGB(0,200,0) or Color3.fromRGB(200,0,0)
        toggle.Text = "Hitbox Expander : " .. (hitboxEnabled and "ON" or "OFF")
    end)

    -- Slider Hitbox Size (funcional)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1,0,0,40)
    label.Text = "Hitbox Size: " .. hitboxSize
    label.TextColor3 = Color3.new(1,1,1)
    label.TextScaled = true
    label.Parent = Content

    local bar = Instance.new("Frame")
    bar.Size = UDim2.new(0.9,0,0,25)
    bar.Position = UDim2.new(0.05,0,0.6,0)
    bar.BackgroundColor3 = Color3.fromRGB(60,60,60)
    bar.Parent = Content
    Instance.new("UICorner", bar).CornerRadius = UDim.new(1,0)

    local knob = Instance.new("Frame")
    knob.Size = UDim2.new(0.08,0,1.4,0)
    knob.Position = UDim2.new((hitboxSize-5)/(40-5),0,-0.2,0)
    knob.BackgroundColor3 = Color3.fromRGB(0,170,255)
    knob.Parent = bar
    Instance.new("UICorner", knob).CornerRadius = UDim.new(1,0)

    local dragging = false
    bar.InputBegan:Connect(function(i) if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then dragging = true end end)
    uis.InputEnded:Connect(function(i) if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end end)

    runService.RenderStepped:Connect(function()
        if dragging then
            local mouse = uis:GetMouseLocation()
            local percent = math.clamp((mouse.X - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)
            hitboxSize = math.floor(5 + (40 - 5) * percent)
            knob.Position = UDim2.new(percent, 0, -0.2, 0)
            label.Text = "Hitbox Size: " .. hitboxSize
        end
    end)
end

local function showAimTab()
    clearContent()
    local sToggle = Instance.new("TextButton")
    sToggle.Size = UDim2.new(1,0,0,60)
    sToggle.BackgroundColor3 = silentAimEnabled and Color3.fromRGB(0,200,0) or Color3.fromRGB(200,0,0)
    sToggle.Text = "Silent Aim : " .. (silentAimEnabled and "ON" or "OFF")
    sToggle.TextColor3 = Color3.new(1,1,1)
    sToggle.TextScaled = true
    sToggle.Parent = Content
    Instance.new("UICorner", sToggle).CornerRadius = UDim.new(0,10)
    sToggle.MouseButton1Click:Connect(function()
        silentAimEnabled = not silentAimEnabled
        sToggle.BackgroundColor3 = silentAimEnabled and Color3.fromRGB(0,200,0) or Color3.fromRGB(200,0,0)
        sToggle.Text = "Silent Aim : " .. (silentAimEnabled and "ON" or "OFF")
    end)

    local aToggle = Instance.new("TextButton")
    aToggle.Size = UDim2.new(1,0,0,60)
    aToggle.BackgroundColor3 = autoShootEnabled and Color3.fromRGB(0,200,0) or Color3.fromRGB(200,0,0)
    aToggle.Text = "Auto Shoot Avanzado : " .. (autoShootEnabled and "ON" or "OFF")
    aToggle.TextColor3 = Color3.new(1,1,1)
    aToggle.TextScaled = true
    aToggle.Parent = Content
    Instance.new("UICorner", aToggle).CornerRadius = UDim.new(0,10)
    aToggle.MouseButton1Click:Connect(function()
        autoShootEnabled = not autoShootEnabled
        aToggle.BackgroundColor3 = autoShootEnabled and Color3.fromRGB(0,200,0) or Color3.fromRGB(200,0,0)
        aToggle.Text = "Auto Shoot Avanzado : " .. (autoShootEnabled and "ON" or "OFF")
    end)
end

buttons.Esp.MouseButton1Click:Connect(showEspTab)
buttons.Aim.MouseButton1Click:Connect(showAimTab)
buttons.Hitbox.MouseButton1Click:Connect(showHitboxTab)

OpenButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = not MainFrame.Visible
    if MainFrame.Visible then showEspTab() end
end)

-- =============== FUNCIONES ===============
-- Chams Arcoíris
spawn(function()
    local hue = 0
    while true do
        hue = (hue + 3) % 360
        if chamsEnabled then
            for _, hl in pairs(highlights) do
                if hl then hl.FillColor = Color3.fromHSV(hue/360, 1, 1) end
            end
        end
        task.wait(0.08)
    end
end)

local function updateChams()
    for _, plr in pairs(game.Players:GetPlayers()) do
        if plr ~= player and plr.Character then
            if chamsEnabled then
                if not highlights[plr] then
                    local hl = Instance.new("Highlight")
                    hl.Adornee = plr.Character
                    hl.FillTransparency = 0.4
                    hl.OutlineTransparency = 0
                    hl.Parent = plr.Character
                    highlights[plr] = hl
                end
            else
                if highlights[plr] then highlights[plr]:Destroy() highlights[plr] = nil end
            end
        end
    end
end

local function updateHitbox()
    for _, plr in pairs(game.Players:GetPlayers()) do
        if plr ~= player and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
            local root = plr.Character.HumanoidRootPart
            if hitboxEnabled then
                root.Size = Vector3.new(hitboxSize, hitboxSize, hitboxSize)
                root.Transparency = 0.8
                root.CanCollide = false
            else
                root.Size = Vector3.new(2,2,1)
                root.Transparency = 1
                root.CanCollide = true
            end
        end
    end
end

-- Auto Shoot Avanzado (Estilo DanHub)
spawn(function()
    while true do
        task.wait(0.025)
        if not autoShootEnabled then continue end

        local closest = nil
        local minDist = math.huge

        for _, plr in pairs(game.Players:GetPlayers()) do
            if plr ~= player and plr.Character and plr.Character:FindFirstChild("Head") then
                local hum = plr.Character:FindFirstChild("Humanoid")
                if hum and hum.Health > 0 then
                    local screenPos, onScreen = camera:WorldToViewportPoint(plr.Character.Head.Position)
                    if onScreen then
                        local dist = (camera.CFrame.Position - plr.Character.Head.Position).Magnitude
                        if dist < minDist and dist < 400 then
                            minDist = dist
                            closest = plr.Character.Head
                        end
                    end
                end
            end
        end

        if closest then
            camera.CFrame = camera.CFrame:Lerp(CFrame.lookAt(camera.CFrame.Position, closest.Position), 0.35)
            mouse1click()
            task.wait(0.08) -- Fire rate equilibrado
        end
    end
end)

runService.RenderStepped:Connect(function()
    updateChams()
    updateHitbox()
end)

print("✅ ZACK V1 - Hitbox con Slider funcional + Auto Shoot Avanzado")
game.StarterGui:SetCore("SendNotification", {Title="ZACK V1", Text="Slider Hitbox + Auto Shoot mejorado", Duration=6})
