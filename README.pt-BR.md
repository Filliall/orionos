<p align="center">
  <img src="assets/orion-os-logo.jpg" alt="Orion OS" width="220" />
</p>

<h1 align="center">Orion OS</h1>

<p align="center">
  <a href="README.md">English</a> | <strong>Português (BR)</strong>
</p>

<p align="center">
  <a href="https://sourceforge.net/projects/orion-os/files/3.0.2/">
    <img src="https://img.shields.io/badge/Baixar_Orion_OS_3.0.2-SourceForge-FF6600?style=for-the-badge&logo=sourceforge&logoColor=white" alt="Baixar Orion OS 3.0.2 no SourceForge" />
  </a>
</p>

O **Orion OS** é um sistema operacional Linux independente, de uso geral e construído do zero — projetado para oferecer **rapidez, fluidez, estabilidade e confiabilidade** no dia a dia. Ele não é derivado de nenhuma outra distribuição e foi feito para ser um sistema sério, pronto para uso, que facilita a sua rotina sem atrapalhar o seu trabalho.

Feito para a vida real: **trabalho, jogos, edição, comunicação, desenvolvimento e segurança** — tudo em um único ambiente leve, limpo e responsivo.

- **Independente desde a base**: arquitetura pura 64-bit (`x86_64`) construída do zero com **SysVinit** e kernel Linux personalizado (`7.4.0-orion-os`), focado em baixa latência e agilidade.
- **Zenith DE (Wayland)**: ambiente gráfico próprio, moderno e fluido, pensado para manter o fluxo de trabalho suave, sem distrações e veloz até em hardware do dia a dia.
- **Pronto para Trabalho e Criação**: ferramentas de produtividade, documentos, planilhas, edição gráfica/áudio/vídeo e stack completa de desenvolvimento (Java, Python, Qt6, VS Code e compiladores nativos).
- **Pronto para Jogos**: otimizado para desempenho e compatibilidade, com suporte a camadas de tradução e launchers modernos para rodar sua biblioteca com fluidez (GE-Proton, Heroic, Epic Games Launcher e jogos nativos Linux).
- **Comunicação e Dia a Dia**: navegação rápida, chat, voz e acesso remoto integrados à sua rotina (Orion Browser, Discord, AnyDesk e apps web modernos) — um verdadeiro facilitador diário.
- **Orion App**: gerenciador de aplicativos unificado, criado para facilitar a instalação da grande maioria dos pacotes de forma simples e direta — trazendo os programas que você precisa sem complicação.
- **Segurança e Controle**: base enxuta, estrutura transparente, releases assinadas (`SHA-256` + GPG) e controle total sobre a sua máquina — sem excessos, sem telemetria forçada e sem surpresas.

## Visão Geral da Arquitetura

O Orion OS une a simplicidade e previsibilidade de uma base UNIX construída do zero ao acabamento de um desktop moderno:

```text
Orion OS 3.0.1 (Zenith Edition)
├── Kernel       Linux 7.4.0-orion-os (x86_64, customizado)
├── Init         SysVinit (Pure64, enxuto e previsível)
├── Desktop      Zenith DE (sessão Wayland)
├── Pacotes      orion-pkg e Orion App (instalação unificada de software)
├── Toolchain    orion-toolchain (compiladores nativos e stack dev)
├── Navegador    Orion Browser
└── Releases     ISOs assinadas com manifestos SHA-256 e chaves GPG
```

## Orion App

Um dos grandes diferenciais do Orion OS é o **Orion App** — pensado para descomplicar o gerenciamento de programas e permitir instalar a **grande maioria dos pacotes** em um só lugar. Mesmo em um sistema Linux independente e construído do zero, instalar, atualizar e gerenciar aplicativos continua prático, rápido e acessível para qualquer usuário.

## Feito Para

| Área | Foco |
| :--- | :--- |
| **Dia a Dia** | Boot rápido, interface limpa, baixo consumo de recursos e experiência que facilita sua rotina |
| **Trabalho e Dev** | Compiladores, IDEs, runtimes, suíte office e multitarefa confiável |
| **Jogos** | Kernel ajustado para responsividade, sessão Wayland e compatibilidade com Proton/launchers |
| **Edição e Mídia** | Ferramentas criativas, renderização fluida e áudio/vídeo responsivos |
| **Comunicação** | Navegadores, voz/chat e acesso remoto prontos para equipes e amigos |
| **Segurança** | Superfície de ataque reduzida, base independente e releases assinadas criptograficamente |

## Repositórios Públicos

| Repositório | Descrição |
| :--- | :--- |
| [`orionos`](https://github.com/Filliall/orionos) | Hub principal, visão geral e documentação do Orion OS |
| [`zenith-de`](https://github.com/Filliall/zenith-de) | Ambiente gráfico Zenith DE (Wayland) |
| [`orion-pkg`](https://github.com/Filliall/orion-pkg) | Gerenciador de pacotes do Orion OS |
| [`orion-lang`](https://github.com/Filliall/orion-lang) | Linguagem de programação voltada para software confiável e eficiente |
| [`neuro-grid-theme`](https://github.com/Filliall/neuro-grid-theme) | Tema para KDE 6 |

## Releases e Verificação

Baixe a versão mais recente no SourceForge:

<p>
  <a href="https://sourceforge.net/projects/orion-os/files/3.0.2/">
    <img src="https://img.shields.io/badge/SourceForge-Baixar_3.0.2-FF6600?style=for-the-badge&logo=sourceforge&logoColor=white" alt="Baixar Orion OS 3.0.2 no SourceForge" />
  </a>
</p>

As versões oficiais são distribuídas com manifestos de soma de verificação (`*.sha256`) e assinaturas criptográficas destacadas (`*.asc` / `*.sig`), permitindo que qualquer pessoa verifique a integridade da imagem antes de instalar.

## Fontes Oficiais e Política de Marca

As imagens ISO oficiais do **Orion OS** são distribuídas **exclusivamente** por meio de:

- **Site Oficial:** https://orionos.com.br/
- **SourceForge Oficial:** https://sourceforge.net/projects/orion-os/
- **DistroWatch** e suas referências oficiais que apontem para os canais acima

> **Aviso Importante:**
> - Terceiros **não estão autorizados** a publicar builds ou ISOs modificadas/não oficiais utilizando o nome **Orion OS**, nomes de edições ou o logo oficial.
> - Cópias baixadas fora dos canais oficiais **não recebem suporte, atualizações, correções de segurança nem novidades**.
> - A **QuarksApps Teams** **não se responsabiliza** por riscos de segurança, danos ou problemas causados por qualquer ISO do Orion OS obtida fora dos links oficiais listados acima.

## Licença

Este projeto é distribuído sob a **[Licença MIT](LICENSE)**.

Você tem liberdade para **usar, copiar, modificar, mesclar, publicar e distribuir** este projeto (inclusive em trabalhos derivados), **desde que mantenha a referência e os créditos à origem** (**Orion OS — QuarksApps Teams** e o aviso de licença original).

Seguimos evoluindo continuamente o Orion OS e os demais produtos do ecossistema — créditos mantidos ajudam a fortalecer a comunidade e o desenvolvimento do projeto.

> *Componentes de terceiros incluídos no sistema operacional (como o kernel Linux, ferramentas GNU, Qt e demais pacotes) permanecem regidos por suas próprias licenças originais.*

## Links

- **Download (SourceForge):** https://sourceforge.net/projects/orion-os/files/3.0.2/
- **Site:** https://orionos.com.br/
- **Documentação:** https://orionos.com.br/
- **Suporte:** https://quarksapps.com/
- **GitHub:** https://github.com/Filliall/orionos

---

Desenvolvido e mantido por **QuarksApps Teams**.  
*Orion OS — Rápido. Fluido. Independente. Feito para o seu dia a dia.*
