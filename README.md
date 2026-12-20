# Krypton Launcher

Launcher desktop e camada de integração construído em **Electron** para Windows (x64), projetado para isolamento de perfis, backup automatizado de saves, orquestração de mods/runtimes, telemetria de hardware e auto-update via GitHub — com perfis dedicados para **NVIDIA GeForce GTX 1660 SUPER (6 GB)**.

> **Aviso de Segurança e Distribuição**
> - **Canal Oficial Único:** qualquer binário, espelho ou reupload distribuído fora deste repositório e do atualizador nativo não é confiável. A Krypton **não recomenda** e não se responsabiliza por cópias, clones ou pacotes alterados por terceiros.
> - **Ciclo de Vida Automatizado:** após a instalação inicial pela release oficial, as próximas atualizações do launcher são verificadas e aplicadas automaticamente dentro do próprio aplicativo (quando habilitado em *Configurações → Launcher*). Não é necessário caçar arquivos ou patches avulsos.
> - **Sem Payload de Jogo:** este projeto **não** distribui ROMs, ISOs ou a build completa de ~208 GB. É estritamente necessário que o usuário possua a sua própria instalação/cópia local.
> - **Referências Internas Herdadas:** por integrar e adaptar componentes de ecossistemas da comunidade, identificadores internos, caminhos ou strings de log referentes a **LARP** e **AURA** podem aparecer em arquivos ou em tempo de execução.

## Arquitetura e Módulos

- **Inicialização & Pre-Flight (`Jogar` / `Antes de jogar`):** vinculação de caminhos (jogo, saves e mods), backup/restauração em snapshot, indicador de saúde do PC e checklist pré-execução (fechamento de processos em segundo plano, plano de energia e apoio de FPS).
- **Matriz de Projetos (`Projetos`):** metadados e notas de versão, incluindo `Krypton GTX 1660 Super 6 GB Edition` (fluxos `settings.ini` / `C:\Krypton`) e entradas da comunidade (`VODKA`, `VODKA MINI`, `Project Relative`, `Starting Lords`, `Coreg`, `Kalmeng`).
- **Mods & Ferramentas (`Mods`):** backup/exportação da pasta de mods, atalhos oficiais no GitHub (`Spotify Radio`, `ModStar`, `Komorebi`), otimização NVIDIA GTX 1660, verificação VC++ 2015–2022, limpeza de cache de shaders e instalação opcional do VSD 3.0.3.
- **Telemetria & Diagnóstico (`Desempenho` / `Configurar PC`):** leitura em tempo real de CPU, RAM, GPU, VRAM e temperatura, captura de tela, além de auditoria de driver, VRAM, paginação do Windows, RAM, compatibilidade, shader cache, energia e espaço em disco.
- **Runtimes & Console (`Runtimes` / `Console`):** verificação/importação de DLLs e runtimes e stream de logs em tempo real com ações de copiar e limpar.
- **Configuração & Perfil (`Configurações` / `Player`):** presets granulares (*Imagem*, *Densidade e detalhe*, *Sombras e RT*, *Qualidade*, *Jogo*, *Perfil Krypton* vs. *Perfil Personalizado*), *Modo Booster*, backup automático, controle de auto-update, estatísticas de tempo jogado e temas.

## Alvo e Requisitos

- **SO:** Windows 10 / Windows 11 (64 bits)
- **Perfil de Referência:** NVIDIA GeForce GTX 1660 SUPER (6 GB) — outras GPUs podem exigir ajuste manual de presets.
- **Integridade:** valide os arquivos da release contra o `SHA256SUMS.txt` publicado antes da execução.

## Créditos, Ferramentas e Atribuição

- **Base e Linhagem (LARP / AURA):**
  - **AURA (`v1.1.2` / `nogueiraaaabb/aura`):** base de referência e correções/ajustes retrabalhados para o perfil do Krypton.
  - **BregaZK:** autor do **Aura Launcher** (no upstream do AURA, distribuído com autorização fora da licença GPL-2.0).
  - **Kero:** agradecimentos registrados no upstream do AURA por testes e relatos em ambiente Windows / AMD.
  - **LARP:** base/referência estrutural que pode aparecer em nomes, caminhos ou logs internos.
  - **Licença da base:** o upstream do AURA declara **GPL-2.0** na base; os direitos e termos originais de cada componente pertencem aos respectivos autores.
- **Módulos e Runtimes de Terceiros:** `VODKA`, `Project Relative`, `PortWatch`, `Spotify Radio`, `ModStar`, `Komorebi`, `VSD` e runtimes de sistema permanecem sob autoria e licença de seus respectivos mantenedores, sem afiliação ou endosso oficial ao Krypton.
- **Engenharia e Ferramentas de IA:** desenvolvido e iterado com **Claude Code**, **Gemini** e **GitHub Copilot**, somados à compilação, testes e auditoria manual do mantenedor do projeto Krypton.
