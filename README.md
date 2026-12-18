# NEON//DRIFT

Protótipo de corrida 3D arcade em mundo aberto com estética cyberpunk: cidade procedural, chuva, néon, tráfego, drones, semáforos, drift, efeitos de impacto e áudio sintetizado.

## Jogar

Quando o GitHub Pages estiver ativo: **https://adwbalbi.github.io/Game_NeonDrift/**

Para jogar localmente, inicia um servidor na pasta do projeto (por exemplo, `python -m http.server 8080`) e abre `http://localhost:8080`.

## Controlos

| Tecla | Ação |
| --- | --- |
| `W` / `↑` | Acelerar |
| `S` / `↓` | Travar / marcha-atrás |
| `A` / `←` | Virar à esquerda |
| `D` / `→` | Virar à direita |
| `Espaço` | Travão de mão / drift |
| `C` | Alternar modo livre / rota arcade |
| `R` | Reposicionar o carro |
| `Esc` ou botão `MENU` | Pausar / voltar ao menu |
| Botão `SOM` | Ligar ou desligar o áudio |

## Modos

- **Modo livre:** condução livre pela grelha da cidade, sem cronómetro obrigatório.
- **Rota arcade (`C`):** sequência de 8 checkpoints com pilar luminoso e seta direcional. O cronómetro arranca ao ativar a rota e o melhor tempo fica guardado no `localStorage` do browser. Ao passar o 8.º checkpoint a prova termina com o ecrã **ROTA CONCLUÍDA** (tempo final, melhor tempo e indicação `NOVO RECORDE`), com as ações **CORRER DE NOVO**, **MODO LIVRE** e **MENU**. `C` alterna entre modo livre e rota ou reinicia a rota; `Esc`/`MENU` pausa a sessão e mostra o recorde; `NOVA SESSÃO` reinicia o carro, o trânsito, os cones e a rota.

## Cidade viva

- Tráfego instanciado nas 7×7 avenidas, com semáforos nos cruzamentos, curvas de 90° ocasionais (respeitando o semáforo e o espaço livre) e limites dentro do perímetro da cidade.
- Colisões com o trânsito têm física leve por veículo (impulso, guinada temporária e recuperação) para impactos frontais, laterais e traseiros, com faíscas, tremor de câmara e som sintetizado.
- Drones voadores, cones derrubáveis e barreiras decorativas completam a atmosfera.

## Tecnologia

O jogo foi criado inteiramente num único `index.html`, usando Three.js carregado via CDN e APIs nativas do browser. Não são usados modelos 3D, imagens ou ficheiros de áudio externos.
