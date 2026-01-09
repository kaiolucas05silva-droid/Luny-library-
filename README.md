-- Luny's Library | Custom Cinza Stealth by LunyThegoatx (para Kaio) - Janeiro 2026

local redzlib = loadstring(game:HttpGet("https://raw.githubusercontent.com/tlredz/Library/refs/heads/main/V5/Source.lua"))()

-- Tema Cinza puro (medium gray clean, discreto e stealth)
redzlib.Themes.Cinza = {
    ["Color Hub 1"] = ColorSequence.new({
        ColorSequenceKeypoint.new(0.00, Color3.fromRGB(80, 80, 80)),
        ColorSequenceKeypoint.new(0.50, Color3.fromRGB(100, 100, 100)),
        ColorSequenceKeypoint.new(1.00, Color3.fromRGB(80, 80, 80))
    }),
    ["Color Hub 2"] = Color3.fromRGB(90, 90, 90),        -- Fundo principal
    ["Color Stroke"] = Color3.fromRGB(120, 120, 120),    -- Bordas sutis
    ["Color Theme"] = Color3.fromRGB(170, 170, 170),     -- Accent / highlights
    ["Color Text"] = Color3.fromRGB(235, 235, 235),      -- Texto principal claro
    ["Color Dark Text"] = Color3.fromRGB(190, 190, 190)  -- Texto secundário
}

-- Força tamanho exato 400x280 + tema Cinza (vai salvar no .json depois)
redzlib.Save.UISize = {400, 280}
redzlib.Save.Theme = "Cinza"

-- Cria a janela com título e subtítulo custom (by LunyThegoatx)
local Window = redzlib:MakeWindow({
    Name = "Luny's Library",           -- Título principal
    SubTitle = "by LunyThegoatx",      -- Subtítulo (override do default "by : redz9999")
    SaveFolder = "LunyLibrary"         -- Pasta onde salva o .json (ex: LunyLibrary/redz library V5.json)
})

-- Como a library NÃO tem Notify nativo, usa um Placeholder simples (você pode trocar depois)
-- Opção 1: Print simples (stealth)
print("Luny's Library by LunyThegoatx carregada! Tema Cinza 400x280 🔥")

-- Opção 2: Se quiser algo mais visual, pode adicionar um label no futuro, ou usar outra lib de notify

-- Exemplo rápido de como usar (adiciona uma tab e um botão de teste)
local Tab = Window:MakeTab("Teste Kaio")
Tab:AddButton({
    Name = "Clique aqui",
    Callback = function()
        print("hello do luny Library working")
    end
})

-- Pronto! Pode adicionar mais tabs, toggles, etc. normalmente
