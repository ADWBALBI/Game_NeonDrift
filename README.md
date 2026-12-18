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
- **Rota arcade (`C`):** sequência de 8 checkpoints com pilar luminoso e seta direcional. O cronómetro arranca ao ativar a rota e o melhor tempo fica guardado no `localStorage` do browser. O recorde aparece no HUD e no menu de pausa; `NOVA SESSÃO` reinicia o carro, o trânsito e a rota.

## Tecnologia

O jogo foi criado inteiramente num único `index.html`, usando Three.js carregado via CDN e APIs nativas do browser. Não são usados modelos 3D, imagens ou ficheiros de áudio externos.
