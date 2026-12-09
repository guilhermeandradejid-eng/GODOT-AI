# Buggy de Suspensão — pista de testes e laboratório de colisão (Three.js)

Carrinho low poly com física própria (sem biblioteca de física), em um único `index.html`.
O Three.js r128 vem do cdnjs.

```bash
cd web/buggy
python3 -m http.server 8000   # abra http://localhost:8000 (no celular: http://<ip-do-pc>:8000)
```

## Mecânicas

- **Corpo rígido 6DOF** (posição, velocidade, quaternion, velocidade angular, tensor de inércia de caixa),
  passo fixo de 120 Hz, Euler semi-implícito.
- **Suspensão independente por raycast** nas 4 rodas: mola + amortecedor + batente + barra estabilizadora.
  Molas, amortecedores e bandejas são desenhados e esticam/comprimem com o curso real.
- **Pneus**: atrito lateral, tração e freio limitados pelo círculo de atrito (μ · carga da roda) →
  derrapagem, patinagem, freio de mão que solta a traseira.
- **Motor**: curva de torque, 5 marchas + ré, câmbio automático com corte durante a troca, limitador de giro,
  freio-motor, embreagem que patina na largada; tração 4x4, traseira ou dianteira.
- **No ar**: acelerar levanta o bico, frear abaixa, direção gira o carro. Mostra tempo/distância de cada salto.
- **Colisão** da carroceria com o terreno (capota de verdade), árvores, rochas e placas sólidas, cones que voam.
- **Terreno** heightfield em triângulos — a física lê exatamente a mesma malha que é desenhada.

## Batidas (deformação, boneco e partículas)

- **Deformação**: cada impacto grava um amassado (centro, direção, profundidade, raio) no espaço do carro;
  os vértices da carroceria e os pontos de colisão do casco se deslocam juntos, então o carro amassado
  também bate diferente. Para-choques, para-lamas, teto, faróis, aerofólio e rodas têm "vida" e se soltam
  como destroços com física própria.
- **Boneco de teste (ragdoll)**: 16 partículas Verlet ligadas por ossos e travas, preso ao banco por molas.
  Com cinto (B) aguenta batidas fortes; sem cinto é ejetado bem antes ou quando o carro capota.
  Cada região (cabeça, tronco, braços, pernas) acumula dano e o ícone do HUD muda de cor; o contador
  mostra quantas pancadas o boneco levou.
- **Partículas**: faíscas no metal, lascas, poeira das rodas (com a cor do chão) e fumaça do motor batido.
- **HUD de colisão**: gráfico de força G com pico, estado do boneco e dano do carro. Câmera lenta e
  tremor de câmera em batidas fortes (dá para desligar), linhas de debug dos contatos e forças.

## Pista de testes

Largada no centro, olhando para o norte: **rampas** (lombadas, kicker, mesa e salto grande com rampa de pouso),
**costelas** (leste, ondulação para ver a suspensão trabalhar), **calombos** (articulação das rodas),
**slalom** de cones em asfalto, **cratera** e **morro**.

O jogo começa no **laboratório de colisão** (piso xadrez): pista reta até um **muro de concreto**, rampa que
lança contra um segundo muro, blocos, poste, barreiras e uma **prensa** hidráulica que desce a cada 6 s.
No painel de ajustes há atalhos para o muro, a prensa e a pista off-road.

## Controles

- Toque: arraste no lado esquerdo para virar; pedais à direita (acelerar, freio/ré, freio de mão).
- Teclado: W/S ou setas, A/D, Espaço (freio de mão), R (consertar e reposicionar), C (câmera), B (cinto). Arrastar a tela gira a câmera.
- Botão de ajustes: rigidez da mola, amortecedor, curso, barra estabilizadora, aderência, torque, tração e presets
  (Rally, Monster, Drift), cor do carro, cinto, câmera lenta e debug.
