# AntesQeUFIQUELOUCO — O Jogo

> *"tem um inquilino chato morando na minha mente,*
> *é o meu antigo que não quer olhar pra frente."*

Jogo de dungeon psicológico feito em HTML5 Canvas puro, inspirado na estética e no conceito da música **AntesQeUFIQUELOUCO**. Sem engine, sem dependências, sem instalação — abre no navegador e joga.

---

## 🎮 Como Jogar

| Tecla | Ação |
|---|---|
| `W A S D` ou `↑ ← ↓ →` | Mover |
| Andar no microfone | Ativar o verso |
| Andar na fita (azul) | Coletar |
| Chegar na porta (dourada) | Fugir da mente |

**Objetivo:** colete pelo menos 1 fita cassete e chegue à porta antes de enlouquecer.

---

## 🧠 Conceito

O jogo é uma extensão visual e interativa da música. O jogador controla o artista gravando no home studio visto de cima — enquanto a **sombra**, o antigo eu, vaga pelo quarto com vontade própria.

- A sombra usa **pathfinding real (BFS)** para te encontrar pelos corredores
- Ela fica **mais rápida** a cada fita coletada
- A **sanidade** cai com o tempo e cai mais rápido quando ela está perto
- Quanto menor a sanidade, mais **roxa e distorcida** fica a tela
- O jogo nunca explica o que está acontecendo — ele só acontece

---

## ⚙️ Tecnologia

- **HTML5 Canvas** puro — zero dependências
- **JavaScript** vanilla
- **BFS (Busca em Largura)** para o pathfinding da sombra
- **Partículas** procedurais
- **Grain cinematográfico** e vinheta em tempo real
- Loop perfeito de animação via `requestAnimationFrame`

---

## 📁 Estrutura
```
antesqeufiqueloucо/
└── index.html    ← jogo completo em um único arquivo
```

---

## 🚀 Rodar Localmente
```bash
git clone https://github.com/seuusuario/antesqeufiqueloucо.git
cd antesqeufiqueloucо
# abre o index.html no navegador — pronto
```

Não precisa de servidor, Node, npm ou nada. Só o arquivo e o Chrome.

---

## 🎵 Sobre a Música

**AntesQeUFIQUELOUCO** explora paranoia social, ego como mecanismo de defesa e a dualidade entre o eu presente e o eu passado. O jogo traduz esse conflito em mecânica: você nunca consegue se livrar da sombra — só consegue chegar na porta antes que ela te alcance.

---

## 📸 Elementos Visuais

| Elemento | Significado |
|---|---|
| 🟦 Fita cassete | Memória a ser coletada |
| 🟣 Sombra com fone | O antigo eu — ele também gravava |
| 🟡 Porta | A saída da mente |
| 🎤 Microfone | O presente — onde o artista está |
| 🔴 REC piscando | Tudo está sendo gravado. sempre. |
| 🟣 Vinheta roxa | Paranoia aumentando |

---

## 📄 Licença

MIT — usa, modifica, distribui à vontade.

---

*feito com HTML puro e paranoia.*
