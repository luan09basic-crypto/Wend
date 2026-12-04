Jogadores locais = jogo:ObterServiço("Jogadores")
local UserInputService = game:GetService("UserInputService")
jogador local = Players.LocalPlayer

gui local = Instance.new("ScreenGui")
gui.Name = "VelocidadePuloUI"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

-- valores
velocidade local = 16
pulo local = 7
passo local = 1

-- função aplicar
função local aplicar()
	char local = player.Character
	se char e char:FindFirstChild("Humanoid") então
		local hum = char.Humanoid
		hum.WalkSpeed ​​= velocidade
		hum.UseJumpPower = false
		hum.JumpHeight = pulo
	fim
fim

-- principal do frame
local frame = Instance.new("Frame")
frame.Size = UDim2.fromScale(0.35, 0.6)
frame.Position = UDim2.fromScale(0.05, 0.2)
frame.BackgroundColor3 = Color3.fromRGB(20,20,20)
frame.BorderSizePixel = 0
frame.Parent = gui
Instance.new("UICorner", frame).CornerRadius = UDim.new(0,15)

-- ===== SISTEMA DE ARRASTAR (FLUTUANTE) =====
arrastar local = falso
local dragStart
local startPos

frame.InputBegan:Connect(function(input)
	se input.UserInputType == Enum.UserInputType.MouseButton1
	ou input.UserInputType == Enum.UserInputType.Touch então
		arrastando = verdadeiro
		dragStart = input.Position
		startPos = frame.Position

		input.Changed:Connect(function()
			se input.UserInputState == Enum.UserInputState.End então
				arrastar = falso
			fim
		fim)
	fim
fim)

UserInputService.InputChanged:Connect(function(input)
	se arrastar e (input.UserInputType == Enum.UserInputType.MouseMovement
	ou input.UserInputType == Enum.UserInputType.Touch) então
		delta local = input.Position - dragStart
		frame.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	fim
fim)

-- função criar botão
função local criarBotao(texto, pos, cor)
	local b = Instance.new("TextButton")
	b.Size = UDim2.fromScale(0.18, 0.12)
	b.Position = pos
	b.Text = texto
	b.TextScaled = true
	b.Font = Enum.Font.GothamBold
	b.TextColor3 = Color3.new(1,1,1)
	b.BackgroundColor3 = cor
	b.Parent = frame
	Instance.new("UICorner", b).CornerRadius = UDim.new(0,10)
	retornar b
fim

-- ===== PULO =====
local puloTitulo = Instance.new("TextLabel")
puloTitulo.Size = UDim2.fromScale(1,0.1)
puloTitulo.Text = "PULO"
puloTitulo.TextScaled = true
puloTitulo.Font = Enum.Font.GothamBold
puloTitulo.TextColor3 = Color3.new(1,1,1)
puloTitulo.BackgroundTransparency = 1
puloTitulo.Parent = frame

local puloValor = Instance.new("TextLabel")
puloValor.Size = UDim2.fromScale(0.4,0.1)
puloValor.Position = UDim2.fromScale(0.3,0.1)
puloValor.Text = tostring(pulo)
puloValor.TextScaled = true
puloValor.Font = Enum.Font.Gotham
puloValor.TextColor3 = Color3.new(1,1,1)
puloValor.BackgroundTransparency = 1
puloValor.Parent = frame

local puloMenos = criarBotao("-", UDim2.fromScale(0.05,0.1), Color3.fromRGB(150,0,0))
local puloMais = criarBotao("+", UDim2.fromScale(0.77,0.1), Color3.fromRGB(0,150,0))

-- ===== VELOCIDADE =====
local velTitulo = Instance.new("TextLabel")
velTitulo.Size = UDim2.fromScale(1,0.1)
velTitulo.Position = UDim2.fromScale(0,0.35)
velTitulo.Text = "VELOCIDADE"
velTitulo.TextScaled = true
velTitulo.Font = Enum.Font.GothamBold
velTitulo.TextColor3 = Color3.new(1,1,1)
velTitulo.BackgroundTransparency = 1
velTitulo.Parent = frame

local velValor = Instance.new("TextLabel")
velValor.Size = UDim2.fromScale(0.4,0.1)
velValor.Position = UDim2.fromScale(0.3,0.45)
velValor.Text = tostring(velocidade)
velValor.TextScaled = true
velValor.Font = Enum.Font.Gotham
velValor.TextColor3 = Color3.new(1,1,1)
velValor.BackgroundTransparency = 1
velValor.Parent = frame

local velMenos = criarBotao("-", UDim2.fromScale(0.05,0.45), Color3.fromRGB(150,0,0))
local velMais = criarBotao("+", UDim2.fromScale(0.77,0.45), Color3.fromRGB(0,150,0))

-- ===== QUANTO POR VEZ =====
local passoTexto = Instance.new("TextLabel")
passoTexto.Size = UDim2.fromScale(0.6,0.1)
passoTexto.Position = UDim2.fromScale(0.05,0.75)
passoTexto.Text = "quanto tempo?"
passoTexto.TextScaled = true
passoTexto.Font = Enum.Font.Gotham
passoTexto.TextColor3 = Color3.new(1,1,1)
passoTexto.BackgroundTransparency = 1
passoTexto.Parent = frame

local passoBox = Instance.new("TextBox")
passoBox.Size = UDim2.fromScale(0.25,0.1)
passoBox.Position = UDim2.fromScale(0.7,0.75)
passoBox.Text = "1"
passoBox.TextScaled = true
passoBox.Font = Enum.Font.Gotham
passoBox.BackgroundColor3 = Color3.fromRGB(40,40,40)
passoBox.TextColor3 = Color3.new(1,1,1)
passoBox.ClearTextOnFocus = false
passoBox.Parent = frame
Instance.new("UICorner", passoBox).CornerRadius = UDim.new(0,8)

passoBox.FocusLost:Connect(function()
	valor local = tonumber(passoBox.Text)
	se valor e valor > 0 então
		passo = valor
	outro
		passoBox.Text = tostring(passo)
	fim
fim)

-- ===== EVENTOS =====
puloMais.MouseButton1Click:Connect(function()
	Pulo += passo
	puloValor.Text = tostring(pulo)
	aplicar()
fim)

puloMenos.MouseButton1Click:Connect(function()
	se pulo - passo > 0 então
		Pulo == passo
		puloValor.Text = tostring(pulo)
		aplicar()
	fim
fim)

velMais.MouseButton1Click:Connect(function()
	velocidade += passo
	velValor.Text = tostring(velocidade)
	aplicar()
fim)

velMenos.MouseButton1Click:Connect(function()
	se velocidade - passo > 0 então
		velocidade == passo
		velValor.Text = tostring(velocidade)
		aplicar()
	fim
fim)

player.CharacterAdded:Connect(function()
	task.wait(0.2)
	aplicar()
fim)
