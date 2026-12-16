<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo.svg" alt="OptimizerPDF" width="420">
  </picture>
</p>

# OptimizerPDF

Aplicação web offline para organizar imagens, juntar e dividir PDFs e reduzir o tamanho de documentos PDF sem depender de serviços externos.

Teste online: [abrir no GitHub Pages](https://guistelmach.github.io/OptimizerPDF/)

Versão atual: 1.22.3  
Autor: Guilherme Medeiros Stelmach (Gui Stelmach)

---

## Visão geral

Este projeto nasceu de uma dor real dentro da empresa em que trabalhei: clientes enviavam diversos prints e comprovantes em imagens, e a equipe precisava organizar tudo em um único PDF para atender a um limite de tamanho muito rígido — em geral 2 MB. Antes, a tarefa era feita manualmente no Microsoft Word: cada imagem era posicionada em uma folha, o arquivo era salvo e, quando excedia o limite, o processo era repetido, criando uma rotina lenta e pouco confiável.

Em muitos casos, quando o arquivo ultrapassava o limite, a solução era abrir o PDF em um navegador, simular a impressão e salvar novamente apenas parte das páginas, repetindo o processo várias vezes para dividir em 2, 3 ou mais partes. Isso demandava tempo, atenção e retrabalho manual, além de aumentar o risco de erro humano.

O OptimizerPDF foi criado para resolver esse problema de forma prática, rápida e segura. Ele organiza automaticamente as imagens em páginas, gera o PDF com o layout adequado e ainda permite dividir PDFs já existentes em partes menores com rapidez. Em vez de gastar mais de 30 minutos em uma tarefa repetitiva, o processo passou a ser concluído em menos de 1 minuto em muitos casos.

Além disso, a decisão de desenvolver toda a solução em um único arquivo HTML com JavaScript puro foi estratégica: o ambiente da empresa era altamente controlado e exigia segurança, isolamento e ausência de dependências externas. A ferramenta foi pensada para funcionar de forma local, sem envio de dados para servidores e sem uso de frameworks, reforçando o princípio de ser "blindada" em termos de infraestrutura e risco operacional.

Hoje, o projeto representa uma solução real para um problema de produtividade e automação de processos internos, demonstrando uma abordagem orientada a resolver desafios concretos com tecnologia simples, eficiente e segura.

O app roda 100% no navegador e trabalha com quatro fluxos principais:

1. Criar um novo PDF a partir de imagens;
2. Juntar vários PDFs em um único PDF, na ordem escolhida;
3. Dividir um PDF existente em partes dentro de um limite;
4. Otimizar um PDF existente para atingir uma meta de tamanho.

O projeto é entregue em um único arquivo HTML com JavaScript e CSS puros, sem dependências externas nem envio de dados a servidores.

## Funcionalidades

- Criação de PDF a partir de imagens em qualquer ordem.
- Reordenação visual por arrastar, mover para cima/baixo e remover itens individualmente.
- Pré-visualização fixa das páginas com destaque cruzado entre a lista e a página selecionada.
- Geração interna de PDF sem usar `window.print()` ou impressora virtual.
- Ajuste automático de qualidade e resolução para respeitar um limite em MB.
- Confirmação explícita antes de baixar um PDF acima do limite.
- União de vários PDFs em um único arquivo, sem recompressão: texto, imagens e layout das páginas são copiados como estão.
- Indicador de etapas em cada ferramenta (por exemplo, Selecionar, Organizar e Gerar), que acompanha o andamento e marca como concluída a etapa do download. Ele é apenas informativo e não interfere no arrastar de imagens ou páginas.
- Menu lateral recolhível (ícone de sanduíche no cabeçalho) para trocar de ferramenta de qualquer tela, com navegação por teclado e fechamento com `Esc`.
- Erros e confirmações (limpar lista, substituir arquivo, descartar seleção) em pop-ups próprios, no lugar das caixas nativas do navegador.
- Notificações rápidas ("download solicitado", "imagens adicionadas") em fila: cada uma tem seu tempo de exibição, some sozinha, pausa ao passar o mouse e pode ser fechada manualmente.
- Pré-visualização em miniaturas de todas as páginas dos PDFs a juntar, com reorganização página a página por arraste (ou pelos botões ↑ e ↓) antes de gerar o arquivo final.
- Divisão de PDF existente em partes com limite por parte e máximo de anexos.
- Preservação do original quando o arquivo já cabe no limite.
- Otimização de PDFs existentes com comparação antes/depois e meta de tamanho.
- Piso de leitura para não degradar excessivamente arquivos que precisam permanecer legíveis.
- Bloqueio de operações com arquivos incompatíveis e mensagens claras sobre o motivo.
- Otimizar copia o PDF inteiro e troca só as imagens, mantendo marcadores, links, formulários e camadas (PDFs assinados só seguem com confirmação, e a assinatura fica inválida). Dividir e Juntar mantêm links externos, carimbos e comentários e removem links internos com aviso.
- Visual renovado: cartões do início com ícone, trilho de etapas, pop-ups e notificações com animações de abertura e fechamento (tokens de movimento `--duration-*` e `--ease-smooth-out`; respeitam `prefers-reduced-motion`).
- Relato de problemas e sugestões: o app prepara uma issue no GitHub com versão, ferramenta, código do erro e navegador; nada é enviado pelo app.
- Tema claro e escuro, com seletor Sistema/Claro/Escuro no cabeçalho (a escolha fica salva neste navegador).
- Otimizar reduz imagens JPEG e PNG (Flate, RGB ou cinza, inclusive com perfil ICC, que é trocado pelo padrão) e compacta sem perdas os fluxos sem compressão, o que também ajuda PDFs só de texto. SMask, Indexed, CMYK, JBIG2, CCITT e JPX não são alterados.
- Abre PDFs com senha (RC4 40/128, AES-128 e AES-256): pede a senha de abertura e a confirmação de autorização, e gera o resultado sem criptografia. PDFs só com restrição de edição/impressão também exigem a confirmação.
- Dividir e Juntar achatam formulários comuns (o preenchimento continua visível) depois do aceite do usuário; assinaturas digitais e formulários XFA continuam bloqueados.
- Lê PDFs salvos por atualização incremental, linearizados, com lixo antes do `%PDF-`, com `/Length` incorreto ou com tabela xref danificada (reconstruída com aviso).
- Aceita PDFs com `/ID`, metadados, idioma e preferências de visualização (preservados ao dividir e otimizar).
- Relatório antes de remover recursos que não mudam a aparência (marcadores, rótulos de página, nomes e anexos, ação ao abrir, estrutura de acessibilidade): o app lista cada um e só continua sem eles após o aceite explícito do usuário. O original nunca é alterado.
- Detecção local de imagens repetidas por conteúdo, evitando duplicações desnecessárias no mesmo lote ou na seleção já carregada.

## Detecção de imagens repetidas

Antes de confirmar a importação, o app compara o conteúdo das imagens por hash SHA-256 e verifica se duas imagens possuem os mesmos bytes. Isso significa que a ferramenta identifica duplicatas mesmo quando os arquivos têm nomes diferentes, tamanhos iguais ou datas diferentes, porque a comparação é feita pelo conteúdo real do arquivo, não por metadados.

O fluxo funciona em duas camadas:

1. o app calcula o hash localmente no navegador;
2. compara esse hash com imagens já carregadas e com as novas do lote atual.

Se encontrar registros equivalentes, abre uma janela de decisão para o usuário escolher entre:

- adicionar todas as imagens, inclusive as repetidas;
- adicionar somente as imagens exclusivas;
- cancelar a importação.

Essa funcionalidade reduz o retrabalho, evita itens redundantes no PDF e evita que uma mesma imagem seja incluída várias vezes por acidente, sem depender de rede ou de servidores externos.

## Como usar

### 1) Criar PDF a partir de imagens

1. Abra `index.html` no navegador ou use a versão publicada no GitHub Pages.
2. Clique em `Criar novo PDF`.
3. Selecione imagens ou arraste-as para a página.
4. Organize a ordem e confirme a pré-visualização.
5. Ajuste o `Limite (MB)` e clique em `Gerar PDF`.
6. O navegador solicitará o download do arquivo final.

Formatos aceitos em imagens: JPG, PNG, WebP, GIF, BMP e AVIF.

Nome padrão do arquivo de saída: `PDFGerado__AAAA-MM-DD.pdf`.

### 2) Juntar PDFs

1. Clique em `Juntar PDFs`.
2. Selecione dois ou mais arquivos PDF ou arraste-os para a página (é possível usar `Adicionar mais` depois).
3. Reorganize: arraste as miniaturas das páginas (ou use ↑ e ↓ em cada página) para definir a ordem final. Os botões ↑ e ↓ da lista de arquivos movem o arquivo inteiro, e `Restaurar ordem` volta à ordem original.
4. Clique em `Juntar e baixar PDF`. O app confere a contagem de páginas e reabre o resultado antes de liberar o download.

Nome padrão do arquivo de saída: `PDFJuntado__AAAA-MM-DD.pdf`.

As páginas são copiadas sem recompressão, então a aparência do documento não muda; só a ordem escolhida é aplicada. As miniaturas são uma prévia aproximada (imagens e formas aparecem; textos viram blocos cinza) e servem apenas para identificar as páginas: o PDF final usa as páginas originais. O título e o autor dos documentos de origem não são copiados. PDFs assinados, com formulários XFA ou camadas são bloqueados com explicação, em vez de terem esses recursos removidos.

### 3) Dividir um PDF existente

1. Clique em `Dividir PDF existente`.
2. Selecione o arquivo PDF.
3. Ajuste o `Limite por parte (MB)` e o `Máx. de anexos`.
4. O app analisa se o arquivo já cabe ou se precisa ser dividido.
5. Se a divisão for liberada, o download em lote pode ser solicitado.

Arquivos protegidos por senha, com anotações, formulários ou recursos que não podem ser preservados podem ser bloqueados com explicação.

### 4) Otimizar um PDF existente

1. Clique em `Otimizar PDF`.
2. Selecione o arquivo PDF.
3. Informe a meta de tamanho desejada em MB.
4. O app analisa as imagens, reduz resolução e qualidade quando necessário e mostra a comparação antes/depois.
5. Se a meta for atingida, o botão de download fica disponível.

O arquivo original nunca é alterado; o resultado sai como um novo PDF com sufixo `_otimizado`.

## Regras de paginação e layout

Quando o app cria um PDF a partir de imagens, a paginação usa um layout em A4, em retrato, com margens e espaçamentos fixos.

- Ordem preservada da lista.
- Imagens verticais consecutivas podem ficar lado a lado quando houver espaço.
- Imagens horizontais ocupam uma linha inteira.
- Máximo de duas linhas por página.
- Espaços por página: 1, 2 ou 4 imagens.
- Ajuste proporcional e centralizado da imagem dentro da célula.

## Tamanho do PDF e otimização

O limite padrão de 2 MB é usado para cenários de anexos com restrição de arquivo. O fluxo de geração é:

1. cada imagem é redimensionada para a área impresa;
2. o PDF é montado e seu tamanho real é medido;
3. se o resultado exceder o limite, o app tenta combinações mais leves até encontrar uma versão aceitável.

Na criação de PDF a partir de imagens, as tentativas de compressão seguem a lógica de resolução e qualidade, em ordem decrescente de peso:

- 200 DPI / 88%
- 200 DPI / 80%
- 160 DPI / 80%
- 160 DPI / 72%
- 130 DPI / 72%
- 110 DPI / 65%

Se mesmo o menor nível não atender ao limite, o app pede confirmação antes de baixar o arquivo acima do teto.

Para otimização de PDF existente, a ferramenta reduz primeiro a resolução e depois a qualidade, apenas até o ponto necessário, respeitando o piso de leitura de 110 DPI e qualidade 65%.

## Arquitetura e funcionamento

O projeto é um único arquivo `index.html` com HTML, CSS e JavaScript puro, sem bibliotecas externas.

```
Interface
  ├─ seleção de imagens ou PDF
  ├─ organização e pré-visualização
  ├─ planejamento de paginação/partes
  └─ geração ou otimização do arquivo

      ├─ leitura local dos arquivos
      ├─ inspeção/validação do PDF
      ├─ redimensionamento e compressão
      ├─ montagem do documento final
      └─ download do arquivo no navegador
```

Principais recursos técnicos:

- PDF gerado internamente com composição manual de páginas e streams de imagem.
- leitura local de imagens com suporte a `createImageBitmap` e `canvas`.
- geração de arquivos em `Blob` e download direto via navegador.
- validação de integridade e regras de divisão para evitar resultados inválidos.
- processamento local e sem rede.

## Segurança e privacidade

- o app não envia arquivos para nenhum servidor;
- não usa cookies nem guarda arquivos: o `localStorage` guarda apenas a preferência de tema e se a ajuda da primeira visita já foi exibida;
- o processamento acontece localmente no navegador;
- a política de segurança do HTML bloqueia conexões de rede e recursos externos;
- o código permanece legível e sem dependências de terceiros.

Para verificar uma distribuição, é possível registrar o hash do arquivo final com:

```bash
sha256sum index.html
```

## Compatibilidade

Recomendado usar um navegador moderno baseado em Chromium, como Google Chrome ou Microsoft Edge.

O app depende de recursos do navegador como `createImageBitmap`, `canvas.toBlob`, `Blob` e download por arquivo local. Em ambientes com políticas rígidas de segurança, o download pode ser bloqueado; nessas situações, é necessário validar o comportamento do navegador antes de distribuir a ferramenta.

## Limitações conhecidas

- PDF gerado a partir de imagens é composto por imagens JPEG e não mantém texto selecionável.
- A página é fixada em A4, em retrato.
- O layout da criação de PDF limita o máximo de duas linhas por página.
- Formatos que o navegador não consegue decodificar, como HEIC em alguns navegadores, podem ser rejeitados.
- PDFs assinados digitalmente ou com formulários XFA continuam bloqueados na divisão e na junção (camadas, só na junção). Formulários comuns são achatados, com confirmação, e perdem a edição. Marcadores, rótulos de página, nomes/anexos, ação ao abrir e estrutura de acessibilidade são removidos somente com confirmação.
- Na junção, o resultado soma os tamanhos dos arquivos de origem (não há compressão); se ficar grande, use `Dividir PDF` ou `Otimizar PDF`. A seleção é limitada a 50 PDFs, e as miniaturas são geradas para as 300 primeiras páginas de cada arquivo (as demais entram normalmente no PDF final, sem miniatura).
- PDFs extremamente grandes ou com muitas páginas aumentam o uso de memória e o tempo de processamento.

## Estrutura do projeto

```text
.
├── index.html   # aplicação completa (HTML, CSS e JavaScript; a marca vai embutida no arquivo)
├── README.md    # documentação do projeto
├── assets/      # identidade visual: logo (claro/escuro) e ícone em SVG, usados no README
└── LICENSE      # licença MIT
```

## Histórico de versões

| Versão | Mudanças principais |
|---|---|
| 1.22.3 | Cabeçalho das ferramentas mais limpo: some a frase explicativa e fica só o título da ferramenta em uso. |
| 1.22.2 | Trilho de etapas compacto, em uma única linha (etapas à esquerda e status à direita). |
| 1.22.1 | Correção: trilho de etapas centralizado, com a mesma largura da área de seleção. |
| 1.22.0 | Visual: tokens de movimento, cartões do início com ícone, trilho de etapas, pop-ups com ícone e animação, notificações com título e detalhe. |
| 1.21.1 | Correção: páginas com `/Trans` (comum em PDFs gerados por ReportLab), `/Dur`, `/PZ`, `/Metadata`, `/LastModified` e `/PieceInfo` não bloqueiam mais Dividir e Juntar. |
| 1.21.0 | Relato de problemas e sugestões por issue do GitHub com texto pré-preenchido (versão, ferramenta, código do erro, navegador). |
| 1.20.0 | Temas: classe `app`, tokens semânticos, tema claro e escuro e seletor de tema. |
| 1.19.0 | Fase 6: Otimizar converte imagens Flate/PNG (RGB/cinza, ICC) em JPEG e compacta fluxos sem compressão sem perdas. |
| 1.18.0 | Fase 5: PDFs com senha (RC4 40/128, AES-128, AES-256) abertos com a senha e confirmação de autorização; resultado sem criptografia. |
| 1.17.0 | Fase 4: formulários achatados ao dividir e juntar (com confirmação); assinaturas bloqueiam dividir e juntar e exigem confirmação explícita no Otimizar; XFA bloqueado. |
| 1.16.0 | Fase 3: Otimizar em cópia integral (mantém marcadores, links, formulários, camadas); Dividir e Juntar com anotações e links externos preservados, links internos removidos com aviso; camadas preservadas ao dividir. |
| 1.15.0 | Fase 2 de aceitação de mais PDFs: cadeia `/Prev` e `/XRefStm` (incrementais e linearizados), cabeçalho deslocado, `/Length` incorreto tolerado, reconstrução da xref com aviso, preditor TIFF e `/DecodeParms` indireto. |
| 1.14.0 | Fase 1 de aceitação de mais PDFs: `/ID`, metadados, idioma e preferências preservados; relatório com aceite para remover marcadores, rótulos, nomes/anexos, ação ao abrir e estrutura de acessibilidade; mensagens de limite alinhadas à política real. |
| 1.13.0 | Indicador de etapas (Selecionar, Organizar/Planejar/Meta, Gerar/Baixar/Conferir) em todas as ferramentas, somente leitura. |
| 1.12.0 | Novo layout: menu lateral recolhível, cartões da tela inicial com selos, erros e confirmações em pop-up e notificações temporárias em fila. O histórico segue desativado e oculto, com o código preservado. |
| 1.11.0 | Juntar PDFs com pré-visualização em miniaturas e reorganização página a página por arraste, com botões ↑ ↓ como alternativa e restauração da ordem original. |
| 1.10.0 | Novo módulo Juntar PDFs: une vários PDFs em um só, na ordem escolhida, sem recompressão, com conferência do resultado antes do download. |
| 1.9.1 | Nova identidade visual: logo no cabeçalho, favicon e pasta `assets/`. |
| 1.9.0 | Novo módulo de otimização de PDF, meta de tamanho, piso de leitura, comparação antes/depois, avisos padronizados e melhor experiência visual. |
| 1.8.x | Ajustes de acessibilidade, responsividade e downloads. |
| 1.7.0 | Novo layout com cabeçalho, menu, título da página e cartões. |
| 1.6.0 | Divisão de PDF grande em partes sem recompressão, com limite de anexos. |
| 1.5.0 | Janela de progresso na geração do PDF, com barra, tentativas e cancelamento. |
| 1.4.0 | Confirmação antes de salvar PDF acima do limite. |
| 1.3.1 | Correção para evitar cópias de imagens ao arrastar itens já anexados. |
| 1.3.0 | Janela de ajuda e orientações para uso. |
| 1.2.0 | Revisão visual da área de trabalho e pré-visualização. |
| 1.1.0 | Ordem preservada, geração interna do PDF, ajuste automático ao limite e miniaturas leves. |
| Inicial | Organização de imagens e geração de PDF pela impressão do navegador. |

## Relatar problemas e contribuir

No menu (☰) há **Relatar problema ou sugerir**, e as mensagens de erro têm **Reportar este erro**. O app gera o texto de uma issue (tipo, título e descrição editáveis, mais os dados técnicos: versão, ferramenta aberta, código do erro, tema, navegador e recursos disponíveis) e abre `https://github.com/GuiStelmach/OptimizerPDF/issues/new` já preenchida, com o rótulo `bug` ou `enhancement`. O app não envia nada por conta própria: o GitHub só é aberto quando você clica em **Abrir no GitHub**, e você revisa e confirma lá. Nomes de arquivos nas mensagens são trocados por `[arquivo]`. Se o texto for grande demais para o link, ele é copiado para a área de transferência. Para contribuir com código, abra uma issue descrevendo a ideia antes do pull request.

## Temas

A classe `app` fica no `<body>` e o atributo `data-theme` no `<html>`. Todas as cores vêm de variáveis CSS no `:root`; um tema é um bloco `:root[data-theme="nome"], .app[data-theme="nome"]` com os mesmos tokens (superfícies, texto, destaque, estados, avisos, sobreposições, cabeçalho e menu). A folha A4 da pré-visualização (`--paper`) permanece branca em todos os temas. Para criar um tema: copie o bloco `dark`, ajuste os valores, registre o nome em `THEMES` e adicione a opção no seletor.

## Licença

Este projeto é distribuído sob a licença [MIT](LICENSE).

## Observações finais

O OptimizerPDF foi construído para ser simples, local e útil em trabalho diário. O objetivo principal é permitir que o usuário resolva a maior parte dos casos sem sair do navegador, preservando o controle do arquivo final e evitando dependência de serviços externos.
