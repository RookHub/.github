<div align="center">

# ♜ RookHub

**Ecossistema de xadrez físico conectado por visão computacional, software embarcado e hardware aberto.**

*Do tabuleiro físico ao PGN, análise local e partidas online — sem depender de tabuleiros eletrônicos caros.*

</div>

---

## O que é o RookHub?

O **RookHub** reúne os projetos de software, motor de regras e hardware desenvolvidos para digitalizar, registrar e conectar partidas jogadas em **tabuleiros de xadrez físicos** usando apenas a câmera de um celular.

---

## Repositórios do Ecossistema

| Projeto | Descrição | Stack / Formato |
| --- | --- | --- |
| **[RookSyncApp](https://github.com/RookHub/RookSyncApp)** | Aplicativo Android que executa a pipeline de visão computacional direto no celular. Inclui modo câmera, modo relógio com sincronização BLE, partidas offline contra motor local, integração com o Lichess (inclusive no tabuleiro físico) e revisão de partidas. | Kotlin, Android, Python, OpenCV |
| **[RookSync](https://github.com/RookHub/RookSync)** | Núcleo e pipeline de visão computacional para rastreamento de partidas em tabuleiro físico: calibração automática, retificação de perspectiva, detecção de mudanças entre lances, inferência e exportação em PGN. | Python, OpenCV, NumPy |
| **[RookHand](https://github.com/RookHub/RookHand)** | Braço articulado modular em "L" (Top-Down 90°) combinando peças impressas em 3D (PETG) e tubos de alumínio Ø 16 mm para enquadrar tabuleiros oficiais (50 × 50 cm). Inclui CAD paramétrico, STLs prontos e guia de montagem. | Build123d (Python), STEP, STL |
| **[RookRules](https://github.com/hanrri/RookRules)** | Motor próprio de regras de xadrez em Python puro sob licença **MIT** (zero dependências de runtime). Implementa `Board`, FEN/EPD, geração de lances validada com Perft, conversão `UCI ↔ SAN` e leitura/escrita de PGN. | Python (MIT) |

---

## Como tudo se conecta

```text
  [ Tabuleiro Físico ]
           │
           ▼  (câmera top-down 90° posicionada com o RookHand)
  [ RookSync / RookSyncApp ]  ──►  Visão computacional + inferência (RookRules)
           │
           ├──►  Exportação PGN & revisão/análise local
           ├──►  Sincronização com relógio (segundo celular via BLE / rede local)
           └──►  Partidas online no Lichess jogadas no tabuleiro físico
```

---

<div align="center">
  <sub>Desenvolvido no ecossistema <strong>RookHub</strong>.</sub>
</div>
