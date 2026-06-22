# EcoQuest - PlayerController

Projeto Base: **EcoQuest**  
Estúdio: **ByteQuest Studios**  
Atividade: **Prática de Movimentação, Física, Vector3 e Captura de Inputs**

Este projeto contém um script `PlayerController.cs` para testar conceitos básicos de programação de jogos digitais na Unity, incluindo posição, escala, distância entre objetos, inputs, movimentação com `Time.deltaTime`, pulo, dash, rotação e patrulha.

---

## Arquivo principal

O script principal do projeto é:

```text
PlayerController.cs
```

Ele deve ser anexado a um GameObject ativo na cena, como um **Cube**, **Sphere** ou personagem.

---

## Configuração na Unity

### Jogador

No GameObject do jogador, adicione:

```text
- PlayerController.cs
- Rigidbody
- Collider
```

Exemplos de objetos que podem ser usados:

```text
- Cube
- Sphere
- Capsule
```

### Chão

No objeto do chão, adicione:

```text
- Collider
- Tag: Chao
```

O chão pode ser um:

```text
- Plane
- Cube achatado
```

A tag `Chao` é importante para permitir que o jogador pule novamente ao tocar no chão.

---

## Controles

```text
W = andar para frente
S = andar para trás
A = mover para a esquerda
D = mover para a direita
Q = rotacionar para a esquerda
E = rotacionar para a direita
Shift = descer e ativar câmera lenta
Space = pular
Z = dash
R = resetar posição
F = travar movimentação
```

---

## Atividades implementadas

### Bloco 1 - Espaço, Transform e Vector3

#### Atividade 1 - Teletransporte Ecológico

No método `Start()`, o personagem começa na posição:

```csharp
transform.position = new Vector3(0, 5, 0);
```

Isso simula o personagem caindo do céu no início da fase.

#### Atividade 2 - Crescimento da Árvore

No método `Start()`, o objeto dobra de tamanho:

```csharp
transform.localScale = new Vector3(2, 2, 2);
```

#### Atividade 3 - Atalho de Direção

O objeto é movido 3 unidades para cima usando `Vector3.up`:

```csharp
transform.position += Vector3.up * 3;
```

#### Atividade 4 - Botão de Pânico

Ao apertar a tecla `R`, o personagem volta para a origem do mundo:

```csharp
transform.position = Vector3.zero;
```

#### Atividade 5 - Distância entre Objetos

O script calcula a distância entre o jogador e um inimigo usando:

```csharp
Vector3.Distance(posJogador, posInimigo);
```

---

### Bloco 2 - Capturando Entradas e Eixos

#### Atividade 6 - Detector de Direção Bruta

O script usa:

```csharp
Input.GetAxisRaw("Horizontal");
```

E imprime no Console:

```text
Direita
Esquerda
Parado
```

#### Atividade 7 - Eixo Vertical Suave

O script usa:

```csharp
Input.GetAxis("Vertical");
```

Esse eixo mostra valores suaves entre `-1` e `1`.

#### Atividade 8 - Pulo Constante de Sapo

Ao apertar `Space`, o personagem pula:

```csharp
rb.AddForce(Vector3.up * forcaPulo, ForceMode.Impulse);
```

#### Atividade 9 - Freio de Emergência

Ao apertar `F`, a movimentação é travada:

```csharp
podeSeMover = false;
```

#### Atividade 10 - Efeito Metralhadora

O código propositalmente errado está comentado:

```csharp
/*
transform.Translate(Vector3.right);
Debug.Log("ATIVIDADE 10 - Movendo sem Time.deltaTime: rápido demais!");
*/
```

Ele demonstra o problema de mover objetos sem `Time.deltaTime`.

---

### Bloco 3 - Movimentação Profissional e Time.deltaTime

#### Atividade 11 - Padrão Ouro de Movimento

O personagem se move usando `Time.deltaTime`, garantindo movimento estável em diferentes computadores:

```csharp
transform.Translate(Vector3.forward * velocidadeMovimento * multiplicadorTempo * Time.deltaTime);
```

#### Atividade 12 - Câmera Lenta Ambiental

Ao segurar `Shift`, o multiplicador de tempo cai para `0.5f`:

```csharp
multiplicadorTempo = 0.5f;
```

Ao soltar, volta para:

```csharp
multiplicadorTempo = 1f;
```

#### Atividade 13 - Dash

Ao apertar `Z`, o personagem dá um dash instantâneo para frente:

```csharp
transform.Translate(Vector3.forward * distanciaDash);
```

O dash não usa `Time.deltaTime` porque é um deslocamento fixo e imediato.

#### Atividade 14 - Cronômetro de Sobrevivência

O tempo sobrevivido é contado com:

```csharp
tempoSobrevivido += Time.deltaTime;
```

#### Atividade 15 - Patrulha Simples de Inimigo

Se `modoPatrulha` estiver ativado no Inspector, o objeto anda de um lado para o outro.

---

## Movimentos extras adicionados

Além das atividades da lista, foram adicionados:

### Movimento lateral

```text
A = mover para a esquerda
D = mover para a direita
```

### Rotação

```text
Q = rotacionar para a esquerda
E = rotacionar para a direita
```

### Descer

```text
Shift = descer
```

### Dash

```text
Z = dash para frente
```

---

## Observações importantes

- O script pode ser testado em uma única esfera ou um único cubo.
- O painel **Console** da Unity será usado para visualizar os `Debug.Log`.
- O personagem precisa de `Rigidbody` para o pulo com física funcionar corretamente.
- O chão precisa ter a tag `Chao`.
- O exercício 10 está comentado para não atrapalhar os outros testes.
- Como `Shift` foi usado tanto para câmera lenta quanto para descer, ele executa as duas funções ao mesmo tempo.

---

## Como testar

1. Abra a Unity.
2. Crie um objeto para o jogador.
3. Adicione o script `PlayerController.cs`.
4. Adicione `Rigidbody` e `Collider` no jogador.
5. Crie um chão com `Collider`.
6. Defina a tag do chão como `Chao`.
7. Aperte Play.
8. Teste os controles no teclado.
9. Observe as mensagens no Console.

---

## Autor

Atividade desenvolvida para a disciplina:

**Fundamentos de Programação de Jogos Digitais**
