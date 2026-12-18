# NEON//DRIFT

Protótipo de corrida 3D arcade em mundo aberto com estética cyberpunk: cidade procedural, chuva, néon, drift, efeitos de impacto e áudio sintetizado.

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
| `R` | Reposicionar o carro |
| `Esc` ou botão `MENU` | Pausar / voltar ao menu |
| Botão `SOM` | Ligar ou desligar o áudio |

## Tecnologia

O jogo foi criado inteiramente num único `index.html`, usando Three.js carregado via CDN e APIs nativas do browser. Não são usados modelos 3D, imagens ou ficheiros de áudio externos.
