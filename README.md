
local QuestSystem = {}

QuestSystem.ActiveQuest = nil

function QuestSystem:StartQuest(questName)
    self.ActiveQuest = questName
    print("Quest started: " .. questName)
end

function QuestSystem:CompleteQuest()
    if self.ActiveQuest then
        print("Quest completed: " .. self.ActiveQuest)
        self.ActiveQuest = nil
    end
end

function QuestSystem:GetActiveQuest()
    return self.ActiveQuest
end

return QuestSystem
