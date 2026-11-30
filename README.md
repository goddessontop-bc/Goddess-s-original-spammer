local Players = game:GetService("Players")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

if playerGui:FindFirstChild("BrookhavenQuickUI") then
	playerGui.BrookhavenQuickUI:Destroy()
end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "BrookhavenQuickUI"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 210, 0, 145)
frame.Position = UDim2.new(0.5, -105, 0.3, 0)
frame.BackgroundColor3 = Color3.fromRGB(25, 28, 36)
frame.BorderSizePixel = 0
frame.Active = true
frame.Draggable = true
frame.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = frame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 32)
title.BackgroundTransparency = 1
title.Text = "Brookhaven Quick Menu"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Font = Enum.Font.GothamBold
title.TextSize = 14
title.Parent = frame

local function getHumanoid()
	local character = player.Character or player.CharacterAdded:Wait()
	return character:FindFirstChildOfClass("Humanoid")
end

local speedBtn = Instance.new("TextButton")
speedBtn.Size = UDim2.new(0.86, 0, 0, 36)
speedBtn.Position = UDim2.new(0.07, 0, 0.3, 0)
speedBtn.BackgroundColor3 = Color3.fromRGB(52, 120, 246)
speedBtn.Text = "Speed Boost: OFF"
speedBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
speedBtn.Font = Enum.Font.GothamSemibold
speedBtn.TextSize = 13
speedBtn.Parent = frame

local speedCorner = Instance.new("UICorner")
speedCorner.CornerRadius = UDim.new(0, 8)
speedCorner.Parent = speedBtn

local jumpBtn = Instance.new("TextButton")
jumpBtn.Size = UDim2.new(0.86, 0, 0, 36)
jumpBtn.Position = UDim2.new(0.07, 0, 0.62, 0)
jumpBtn.BackgroundColor3 = Color3.fromRGB(45, 168, 102)
jumpBtn.Text = "High Jump: OFF"
jumpBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
jumpBtn.Font = Enum.Font.GothamSemibold
jumpBtn.TextSize = 13
jumpBtn.Parent = frame

local jumpCorner = Instance.new("UICorner")
jumpCorner.CornerRadius = UDim.new(0, 8)
jumpCorner.Parent = jumpBtn

local fastSpeed = false
local highJump = false

speedBtn.MouseButton1Click:Connect(function()
	local hum = getHumanoid()
	if not hum then return end
	fastSpeed = not fastSpeed
	if fastSpeed then
		hum.WalkSpeed = 36
		speedBtn.Text = "Speed Boost: ON"
	else
		hum.WalkSpeed = 16
		speedBtn.Text = "Speed Boost: OFF"
	end
end)

jumpBtn.MouseButton1Click:Connect(function()
	local hum = getHumanoid()
	if not hum then return end
	highJump = not highJump
	if highJump then
		hum.UseJumpPower = true
		hum.JumpPower = 90
		jumpBtn.Text = "High Jump: ON"
	else
		hum.UseJumpPower = true
		hum.JumpPower = 50
		jumpBtn.Text = "High Jump: OFF"
	end
end)
