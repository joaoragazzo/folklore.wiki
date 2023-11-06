# Controllers

_Controllers_ são classes herdadas de `MonoBehaviour`, ou seja, que possuem os métodos implícitos `Update`, `Awake` e `Start`. Todos os _controllers_ são instanciados dentro de um objeto vazio chamado _Controllers_ dentro da cena. Atualmente (06/11/2023), existem 3 _Controllers_, só que o mesmo comportamento de se interagir com eles se repete para todos. Todos os controladores estão feitos seguindo o design pattern de [Singleton](https://refactoring.guru/pt-br/design-patterns/singleton), sendo que o objeto está sendo instanciado em uma variável do mesmo tipo da classe sempre chamada `Stats`.

Para interagir com um desses controladores, basta realizar uma chamada ao objeto pertencente a classe e realizar as mudanças/consultas necessárias. Exemplo

```cs
PlayerStatsController.Stats.Health -= 10; // Diminui a vida do jogador em 10
WorldStatsController.Stats.DayCounter == 1; // Verifica se o dia está em 1
```

***

## Player
### Atributos 

```cs
public bool IsAlive { get; set; } // Referente a se está vivo ou morto
public float Health { get; set; } // Referente a vida do jogador. Nunca ficará abaixo de 0.
public float MaxHealth { get; set; } // Vida máxima do jogador.
public float WalkSpeed { get; set; } // Velocidade de caminhada do jogador
public float RunSpeedMultiplier { get; set; } // Multiplicador de velocidade do jogador quando ele correr
public int Strength { get; set; } // Força do jogador (quanto maior a força, menos ataques em árvores precisa para derrubar)
public float CritChance { get; set; } // Chance de realizar um acerto crítico
public float CritMultiplier { get; set; } // Multiplicador de dano de cada acerto crítico
public float AxeRotateSpeed { get; set; } // Velocidade de rotação do machado
public float BaseDamageMultiplier { get; set; } // Multiplicador do dano base
public int Money { get; set; } // Dinheiro do jogador
public bool CanMove { get; set; } // Jogador pode ou não se movimentar
public bool CanTurn { get; set; } // Jogador pode ou não se virar
public bool CanFire { get; set; } // Jogador pode ou não atirara
public bool IsRunning { get; set; } // Jogador está correndo
public bool IsMoving { get; set; } // Jogador está se movendo
public bool IsAttacking { get; set; } // Jogador está atacando
public Vector3 Mouse3DPosition { get; set; } // Posição atual do mouse do jogador
public Vector3 PlayerPosition { get; set; } // Posição atual do molde do jogador
public double RifleDamage { get; set; } // Dano do drone de rifle
public double ShotgunDamage { get; set; } // Dano do drone de shotgun
public double SniperDamage { get; set; } // Dano do drone de sniper
public List<Upgrade> Upgrades { get; set; } // Lista contendo todos os upgrades ativos
public HashSet<CorpoSeco> ZombiesAttacking // Lista contendo todos os corpo-secos atualmente atacando o jogador
```
## World
### Atributos

```cs
public int DayCounter { get; set; } // Contador de dias do jogo
public float Time { get; set; } // Contador de que horas são no jogo (varia de 0 a 360)
public bool IsDay { get; set; } // Booleano se está de dia
public bool IsPaused { get; set; } // Booleano se está pausado
public int DayDurationInSeconds { get; set; } // Duração do dia em segundos
public int NightDurationInSeconds { get; set;  } // Duração da noite em segundos
```

## Difficulty (em trabalho)
### Atributos
```cs
public int difficulty; // Valor da dificuldade atual do jogo
```