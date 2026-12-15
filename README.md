
local LevelSystem = {}

LevelSystem.CurrentXP = 0
LevelSystem.CurrentLevel = 1

function LevelSystem:AddXP(amount)
    self.CurrentXP = self.CurrentXP + amount

    print("XP gained: " .. amount)
    print("Total XP: " .. self.CurrentXP)
end

function LevelSystem:GetLevel()
    return self.CurrentLevel
end

function LevelSystem:SetLevel(level)
    self.CurrentLevel = level
    print("Current level: " .. level)
end

return LevelSystem

