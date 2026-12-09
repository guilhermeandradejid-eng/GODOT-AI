# Buggy de Suspensão — pista de testes (Three.js)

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

## Pista de testes

Largada no centro, olhando para o norte: **rampas** (lombadas, kicker, mesa e salto grande com rampa de pouso),
**costelas** (leste, ondulação para ver a suspensão trabalhar), **calombos** (articulação das rodas),
**slalom** de cones em asfalto, **cratera** e **morro**.

## Controles

- Toque: arraste no lado esquerdo para virar; pedais à direita (acelerar, freio/ré, freio de mão).
- Teclado: W/S ou setas, A/D, Espaço (freio de mão), R (reposicionar), C (câmera). Arrastar a tela gira a câmera.
- Botão de ajustes: rigidez da mola, amortecedor, curso, barra estabilizadora, aderência, torque, tração e presets
  (Rally, Monster, Drift).
