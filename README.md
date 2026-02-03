local WindUI = loadstring(game:HttpGet("https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"))()

local Window = WindUI:CreateWindow({
	Title = "TK-HUD",
	Icon = "door-open", -- 
	Author = "by .ftgs and .ftgs", 


	KeySystem = {                                                               
		Note = "Example Key System. With platoboost, etc.",                     
		API = {                                                                 
			{

				Type = "platoboost", 
				ServiceId = 20069, 
				Secret = "5517797b-6d06-4e51-8500-406edc16426a", 
			},                                                                  

		},                                                                      
	},                            
})


local Tab = Window:Tab({
    Title = "ESP",
    Icon = "bird", -- optional
    Locked = false,
})


local Button = Tab:Button({
    Title = "ESP",
    Desc = "",
    Locked = false,
    Callback = function()
        -- ... -- Simple ESP Structure (Study / Defense Purpose)

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

local ESP_CACHE = {}

local function newESP(player)
	if player == LocalPlayer then return end

	local box = Drawing.new("Square")
	box.Thickness = 2
	box.Color = Color3.fromRGB(255, 0, 0)
	box.Filled = false
	box.Visible = false

	local name = Drawing.new("Text")
	name.Size = 13
	name.Center = true
	name.Outline = true
	name.Color = box.Color
	name.Visible = false

	ESP_CACHE[player] = {box = box, name = name}
end

local function removeESP(player)
	if ESP_CACHE[player] then
		for _,d in pairs(ESP_CACHE[player]) do
			d:Remove()
		end
		ESP_CACHE[player] = nil
	end
end

RunService.RenderStepped:Connect(function()
	for player,esp in pairs(ESP_CACHE) do
		local char = player.Character
		local hrp = char and char:FindFirstChild("HumanoidRootPart")
		local hum = char and char:FindFirstChildOfClass("Humanoid")

		if hrp and hum and hum.Health > 0 then
			local pos, onScreen = Camera:WorldToViewportPoint(hrp.Position)
			if onScreen then
				local scale = 2000 / pos.Z
				esp.box.Size = Vector2.new(scale, scale * 1.4)
				esp.box.Position = Vector2.new(
					pos.X - esp.box.Size.X / 2,
					pos.Y - esp.box.Size.Y / 2
				)
				esp.box.Visible = true

				esp.name.Text = player.Name
				esp.name.Position = Vector2.new(pos.X, pos.Y - esp.box.Size.Y / 2 - 14)
				esp.name.Visible = true
			else
				esp.box.Visible = false
				esp.name.Visible = false
			end
		else
			esp.box.Visible = false
			esp.name.Visible = false
		end
	end
end)

for _,p in ipairs(Players:GetPlayers()) do
	newESP(p)
end

Players.PlayerAdded:Connect(newESP)
Players.PlayerRemoving:Connect(removeESP)

    end
})


