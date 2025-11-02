-- Mobile AimBot Script with Draggable Menu and Icon
local Player = game:GetService("Players").LocalPlayer
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local AimBot = {
    Enabled = false,
    MaxDistance = 50,
    Target = nil,
    MenuVisible = true,
    GUIPosition = UDim2.new(0, 10, 0, 10)
}

-- Function to create GUI (will be called on start and respawn)
local function createGUI()
    -- Clear existing GUI
    if Player.PlayerGui:FindFirstChild("AimBotGUI") then
        Player.PlayerGui.AimBotGUI:Destroy()
    end

    -- Create mobile-friendly GUI
    local ScreenGui = Instance.new("ScreenGui")
    ScreenGui.Name = "AimBotGUI"
    ScreenGui.Parent = Player.PlayerGui

    -- Main Container Frame (Smaller size)
    local MainFrame = Instance.new("Frame")
    MainFrame.Size = UDim2.new(0, 200, 0, 100)
    MainFrame.Position = AimBot.GUIPosition
    MainFrame.BackgroundColor3 = Color3.new(0.1, 0.1, 0.1)
    MainFrame.BorderSizePixel = 2
    MainFrame.BorderColor3 = Color3.new(1, 1, 1)
    MainFrame.Parent = ScreenGui

    -- Mini Toggle Button (Always visible when menu is hidden)
    local MiniToggle = Instance.new("TextButton")
    MiniToggle.Size = UDim2.new(0, 40, 0, 40)
    MiniToggle.Position = AimBot.GUIPosition
    MiniToggle.Text = "☰"
    MiniToggle.TextSize = 16
    MiniToggle.BackgroundColor3 = Color3.new(0.2, 0.2, 0.5)
    MiniToggle.BorderSizePixel = 2
    MiniToggle.BorderColor3 = Color3.new(1, 1, 1)
    MiniToggle.Visible = not AimBot.MenuVisible
    MiniToggle.Parent = ScreenGui

    -- Menu Toggle Button (Inside main frame)
    local ToggleButton = Instance.new("TextButton")
    ToggleButton.Size = UDim2.new(0, 25, 0, 25)
    ToggleButton.Position = UDim2.new(1, -30, 0, 5)
    ToggleButton.Text = "×"
    ToggleButton.TextSize = 14
    ToggleButton.BackgroundColor3 = Color3.new(0.5, 0, 0)
    ToggleButton.BorderSizePixel = 1
    ToggleButton.BorderColor3 = Color3.new(1, 1, 1)
    ToggleButton.Parent = MainFrame

    -- AimBot Toggle Button
    local AimButton = Instance.new("TextButton")
    AimButton.Size = UDim2.new(0, 90, 0, 40)
    AimButton.Position = UDim2.new(0, 10, 0, 35)
    AimButton.Text = "AIM: OFF"
    AimButton.TextSize = 12
    AimButton.BackgroundColor3 = Color3.new(1, 0, 0)
    AimButton.BorderSizePixel = 1
    AimButton.BorderColor3 = Color3.new(1, 1, 1)
    AimButton.Parent = MainFrame

    -- Distance Display
    local DistanceLabel = Instance.new("TextLabel")
    DistanceLabel.Size = UDim2.new(0, 80, 0, 25)
    DistanceLabel.Position = UDim2.new(0, 110, 0, 35)
    DistanceLabel.Text = "Dist: " .. AimBot.MaxDistance
    DistanceLabel.TextSize = 10
    DistanceLabel.BackgroundColor3 = Color3.new(0, 0, 0)
    DistanceLabel.TextColor3 = Color3.new(1, 1, 1)
    DistanceLabel.BorderSizePixel = 1
    DistanceLabel.BorderColor3 = Color3.new(1, 1, 1)
    DistanceLabel.Parent = MainFrame

    -- Increase Distance Button
    local IncreaseButton = Instance.new("TextButton")
    IncreaseButton.Size = UDim2.new(0, 40, 0, 20)
    IncreaseButton.Position = UDim2.new(0, 110, 0, 65)
    IncreaseButton.Text = "+"
    IncreaseButton.TextSize = 12
    IncreaseButton.BackgroundColor3 = Color3.new(0, 0.5, 0)
    IncreaseButton.BorderSizePixel = 1
    IncreaseButton.BorderColor3 = Color3.new(1, 1, 1)
    IncreaseButton.Parent = MainFrame

    -- Decrease Distance Button
    local DecreaseButton = Instance.new("TextButton")
    DecreaseButton.Size = UDim2.new(0, 40, 0, 20)
    DecreaseButton.Position = UDim2.new(0, 155, 0, 65)
    DecreaseButton.Text = "-"
    DecreaseButton.TextSize = 12
    DecreaseButton.BackgroundColor3 = Color3.new(0.5, 0, 0)
    DecreaseButton.BorderSizePixel = 1
    DecreaseButton.BorderColor3 = Color3.new(1, 1, 1)
    DecreaseButton.Parent = MainFrame

    -- Title Label
    local TitleLabel = Instance.new("TextLabel")
    TitleLabel.Size = UDim2.new(0, 120, 0, 25)
    TitleLabel.Position = UDim2.new(0, 10, 0, 5)
    TitleLabel.Text = "DELTA AIM"
    TitleLabel.TextSize = 14
    TitleLabel.TextColor3 = Color3.new(1, 1, 1)
    TitleLabel.BackgroundTransparency = 1
    TitleLabel.Parent = MainFrame

    -- Drag functionality for MainFrame
    local draggingMain = false
    local dragInputMain
    local dragStartMain
    local startPosMain

    local function updateMainPosition(input)
        local delta = input.Position - dragStartMain
        MainFrame.Position = UDim2.new(startPosMain.X.Scale, startPosMain.X.Offset + delta.X, startPosMain.Y.Scale, startPosMain.Y.Offset + delta.Y)
        AimBot.GUIPosition = MainFrame.Position
    end

    MainFrame.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            draggingMain = true
            dragStartMain = input.Position
            startPosMain = MainFrame.Position
            
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    draggingMain = false
                end
            end)
        end
    end)

    MainFrame.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            dragInputMain = input
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if input == dragInputMain and draggingMain then
            updateMainPosition(input)
        end
    end)

    -- Drag functionality for MiniToggle
    local draggingMini = false
    local dragInputMini
    local dragStartMini
    local startPosMini

    local function updateMiniPosition(input)
        local delta = input.Position - dragStartMini
        MiniToggle.Position = UDim2.new(startPosMini.X.Scale, startPosMini.X.Offset + delta.X, startPosMini.Y.Scale, startPosMini.Y.Offset + delta.Y)
        AimBot.GUIPosition = MiniToggle.Position
    end

    MiniToggle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            draggingMini = true
            dragStartMini = input.Position
            startPosMini = MiniToggle.Position
            
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    draggingMini = false
                end
            end)
        end
    end)

    MiniToggle.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            dragInputMini = input
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if input == dragInputMini and draggingMini then
            updateMiniPosition(input)
        end
    end)

    -- Menu toggle functions
    local function hideMenu()
        AimBot.MenuVisible = false
        MainFrame.Visible = false
        MiniToggle.Visible = true
        MiniToggle.Position = AimBot.GUIPosition
    end

    local function showMenu()
        AimBot.MenuVisible = true
        MainFrame.Visible = true
        MiniToggle.Visible = false
        MainFrame.Position = AimBot.GUIPosition
    end

    ToggleButton.MouseButton1Click:Connect(hideMenu)
    MiniToggle.MouseButton1Click:Connect(showMenu)

    -- Toggle function
    AimButton.MouseButton1Click:Connect(function()
        AimBot.Enabled = not AimBot.Enabled
        if AimBot.Enabled then
            AimButton.Text = "AIM: ON"
            AimButton.BackgroundColor3 = Color3.new(0, 1, 0)
        else
            AimButton.Text = "AIM: OFF"
            AimButton.BackgroundColor3 = Color3.new(1, 0, 0)
            AimBot.Target = nil
        end
    end)

    -- Distance adjustment functions
    IncreaseButton.MouseButton1Click:Connect(function()
        AimBot.MaxDistance = AimBot.MaxDistance + 5
        DistanceLabel.Text = "Dist: " .. AimBot.MaxDistance
    end)

    DecreaseButton.MouseButton1Click:Connect(function()
        AimBot.MaxDistance = math.max(5, AimBot.MaxDistance - 5)
        DistanceLabel.Text = "Dist: " .. AimBot.MaxDistance
    end)

    -- Set initial visibility based on saved state
    MainFrame.Visible = AimBot.MenuVisible
    MiniToggle.Visible = not AimBot.MenuVisible

    -- Restore aimbot state
    if AimBot.Enabled then
        AimButton.Text = "AIM: ON"
        AimButton.BackgroundColor3 = Color3.new(0, 1, 0)
    end

    return ScreenGui
end

-- Create initial GUI
createGUI()

-- Character death and respawn handling
local function onCharacterAdded(character)
    -- Recreate GUI after a short delay to ensure player is fully loaded
    wait(1)
    createGUI()
    
    -- Set up death handler for this character
    repeat wait() until character:FindFirstChild("Humanoid")
    
    character.Humanoid.Died:Connect(function()
        AimBot.Target = nil
        if AimBot.Enabled then
            AimBot.Enabled = false
            -- GUI will be recreated on respawn with correct state
        end
    end)
end

-- Handle initial character and respawns
if Player.Character then
    onCharacterAdded(Player.Character)
end

Player.CharacterAdded:Connect(onCharacterAdded)

-- AimBot function
function FindClosestPlayer()
    if not Player.Character or not Player.Character:FindFirstChild("HumanoidRootPart") then
        return nil
    end
    
    local closestDistance = AimBot.MaxDistance
    local closestPlayer = nil
    local playerPos = Player.Character.HumanoidRootPart.Position
    
    for _, player in pairs(game:GetService("Players"):GetPlayers()) do
        if player ~= Player and player.Character and player.Character:FindFirstChild("HumanoidRootPart") and player.Character.Humanoid.Health > 0 then
            local distance = (playerPos - player.Character.HumanoidRootPart.Position).Magnitude
            if distance < closestDistance then
                closestDistance = distance
                closestPlayer = player
            end
        end
    end
    return closestPlayer
end

-- Main loop
RunService.Heartbeat:Connect(function()
    if AimBot.Enabled and Player.Character and Player.Character:FindFirstChild("HumanoidRootPart") then
        AimBot.Target = FindClosestPlayer()
        
        if AimBot.Target and AimBot.Target.Character and AimBot.Target.Character:FindFirstChild("HumanoidRootPart") then
            local TargetHRP = AimBot.Target.Character.HumanoidRootPart
            local Camera = workspace.CurrentCamera
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, TargetHRP.Position)
        end
    end
end)

-- Anti-afk to prevent script disconnection
local VirtualUser = game:GetService("VirtualUser")
Player.Idled:Connect(function()
    VirtualUser:CaptureController()
    VirtualUser:ClickButton2(Vector2.new())
end)

print("AimBot script loaded! Drag the menu or icon to move them. Position is saved between sessions.")