
local Config = require(script.Config)
local LevelSystem = require(script.LevelSystem)
local QuestSystem = require(script.QuestSystem)
local NPCSystem = require(script.NPCSystem)

print("Blox Fruit Bot initialized!")

if Config.Settings.AutoQuest then
    QuestSystem:StartQuest("Starter Quest")
end

if Config.Settings.ShowNotifications then
    print("Bot is ready!")
end

local npcs = NPCSystem:GetNPCs()

print("NPCs detected: " .. #npcs)
print("Current level: " .. LevelSystem:GetLevel())

