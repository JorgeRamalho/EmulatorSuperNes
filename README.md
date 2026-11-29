# EmulatorSuperNes

Emulador de NES e Super Nintendo no navegador, para jogar no computador ou no celular sem instalar um programa.

🌐 **Site:** [https://emulatorsupernes.vercel.app/](https://emulatorsupernes.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/EmulatorSuperNes](https://github.com/JorgeRamalho/EmulatorSuperNes)

## Sobre

A Bancada Retro abre cartuchos de NES e de Super Nintendo direto no navegador. O Donkey Kong Country já vem embutido para jogar na web. Outras ROMs ficam só neste navegador e não entram no Git. O NES usa o jsnes. O Super Nintendo usa o Nostalgist com o núcleo snes9x, baixado na primeira partida.

## Funcionalidades

- Jogar Donkey Kong Country na web, com Jogar e Continuar, também na página só desse jogo
- Abrir outras ROMs `.nes`, `.sfc` ou `.smc` pelo botão ou arrastando o arquivo, inclusive dentro de um `.zip`
- Corrigir sozinho o cabeçalho extra de 512 bytes dos arquivos `.smc`
- Pausar, reiniciar e usar tela cheia
- Salvar rápido e carregar rápido, e gravar o save do cartucho (SRAM) do Super Nintendo neste navegador
- Guardar neste navegador a lista das ROMs abertas e removê-las depois
- Teclado na tela (no NES: setas, X, Z, Enter e Ctrl direito) e controle USB
- Indicador de fps no NES

## Tecnologias

- HTML, CSS e JavaScript
- jsnes, para o NES
- Nostalgist e o núcleo snes9x, para o Super Nintendo
- IndexedDB, para a lista local de ROMs e os saves
- Node.js, só no script que embute a ROM (`npm run embed-rom`)

## Como executar

O site é estático. Não há servidor de desenvolvimento no `package.json`. O Super Nintendo não funciona se o `index.html` for aberto com duplo clique (`file://`). Use um servidor local:

```bash
git clone https://github.com/JorgeRamalho/EmulatorSuperNes.git
cd EmulatorSuperNes
python -m http.server 8765
```

O site abre em `http://127.0.0.1:8765/`. A página só do Donkey Kong Country fica em `http://127.0.0.1:8765/donkey-kong.html`.

Para gerar de novo a ROM embutida, coloque o `.sfc` em `games/roms/` (esse arquivo não vai para o Git) e rode:

```bash
npm run embed-rom
```

Não é preciso rodar `npm install`: o `package.json` não declara dependências.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Bancada completa |
| `donkey-kong.html` | Página só do Donkey Kong Country |
| `script.js` | Lógica do emulador |
| `style.css` | Visual do site |
| `vendor/` | jsnes e Nostalgist |
| `games/` | Jogo na web, ROM embutida e o guia `games/LEIA-ME.md` |
| `scripts/embed-rom.mjs` | Gera o arquivo da ROM embutida |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

O `package.json` declara a licença ISC. Não há arquivo de licença neste repositório.
