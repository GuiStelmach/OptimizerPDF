<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo.svg" alt="OptimizerPDF" width="360">
  </picture>
</p>

<h1 align="center">OptimizerPDF</h1>

<p align="center">
  Ferramentas locais para criar, organizar e otimizar documentos PDF.
</p>

<p align="center">
  <a href="https://guistelmach.github.io/OptimizerPDF/">Abrir o aplicativo</a>
  ·
  <a href="https://github.com/GuiStelmach/OptimizerPDF/issues">Reportar problema</a>
</p>

| Versão | Licença |
|:---:|:---:|
| 1.26.0 | [MIT](LICENSE) |

## Sobre o projeto

O OptimizerPDF é um aplicativo web para tarefas comuns com imagens e PDFs. Ele permite montar um PDF a partir de imagens, juntar ou dividir documentos, reduzir o tamanho de arquivos e extrair imagens incorporadas.

O aplicativo foi desenvolvido em HTML, CSS e JavaScript puros. Os arquivos são processados localmente no navegador, sem bibliotecas externas e sem envio automático dos documentos para um servidor.

## Origem e motivação

O projeto nasceu de uma necessidade concreta em um contexto de trabalho: reunir prints e comprovantes enviados por clientes em um único PDF que respeitasse limites rígidos de tamanho, frequentemente em torno de 2 MB. A preparação manual no Word e a divisão posterior dos arquivos eram tarefas repetitivas, demoradas e sujeitas a retrabalho.

O OptimizerPDF foi criado para simplificar esse fluxo: organizar imagens, gerar o documento e, quando necessário, dividir ou otimizar PDFs existentes. Na rotina que motivou o projeto, uma atividade que podia levar mais de 30 minutos passou a ser concluída em menos de um minuto em muitos casos.

A escolha por uma aplicação autocontida, sem dependências externas e com processamento local também responde ao contexto original: operar em ambientes controlados, reduzir a exposição de documentos e continuar útil sem depender de serviços de terceiros. O resultado é uma ferramenta prática, construída em torno de um problema real de produtividade.

## Funcionalidades

| Ferramenta | O que faz |
|---|---|
| **Criar novo PDF** | Organiza imagens, permite alterar a ordem e gera um PDF em páginas A4. Ajusta resolução e qualidade para tentar respeitar o limite definido. |
| **Juntar PDFs** | Combina documentos na ordem escolhida e permite reorganizar páginas individualmente. As páginas são copiadas sem recompressão. |
| **Dividir PDF** | Separa um PDF em partes conforme o limite de tamanho definido. Se o original já estiver dentro do limite, preserva-o. |
| **Otimizar PDF** | Tenta reduzir o tamanho até a meta, mostra uma comparação antes/depois e preserva o original. |
| **Extrair imagens** | Identifica imagens incorporadas, agrupa os resultados por documento e página e permite baixar cada imagem separadamente. |
| **Atualizações** | Apresenta o histórico de versões com filtros por funcionalidade. |

O aplicativo também inclui tema claro/escuro/sistema, progresso e cancelamento em operações compatíveis, avisos próprios e um fluxo para preparar relatos de problemas.

## Como começar

1. Abra [`index.html`](index.html) em um navegador moderno ou acesse o [aplicativo publicado](https://guistelmach.github.io/OptimizerPDF/).
2. Escolha uma ferramenta no início ou no menu lateral.
3. Selecione os arquivos ou arraste-os para a página.
4. Confira as opções e os resultados antes de solicitar os downloads.

Não é necessário instalar dependências, executar um processo de build ou criar uma conta para usar as ferramentas. O navegador pode apresentar uma confirmação ou bloquear downloads conforme suas configurações.

## Guia rápido

### Criar um PDF a partir de imagens

1. Abra **Criar novo PDF** e selecione ou arraste as imagens.
2. Reordene os itens; escolha 1, 2 ou 4 espaços por página.
3. Defina o limite em MB e selecione **Gerar PDF**.
4. Confira o resultado e o download solicitado pelo navegador.

São aceitos os formatos de imagem que o navegador consegue decodificar, incluindo JPG, PNG, WebP, GIF, BMP e AVIF. O nome padrão do arquivo é `PDFGerado__AAAA-MM-DD.pdf`.

### Juntar PDFs

1. Abra **Juntar PDFs** e selecione pelo menos dois documentos.
2. Reordene os arquivos e, se necessário, as páginas individuais.
3. Selecione **Juntar e baixar PDF**.

O aplicativo confere o resultado antes de liberar o download. A miniatura é aproximada e serve para identificar as páginas; o PDF final usa as páginas originais. O título e o autor dos documentos de origem não são copiados.

### Dividir um PDF

1. Abra **Dividir PDF existente** e selecione o documento.
2. Defina o limite por parte e o máximo de anexos.
3. Confira o plano e solicite o download das partes.

O máximo de anexos é um aviso: se o plano exceder esse número, o aplicativo pede confirmação antes de solicitar o lote.

### Otimizar um PDF

1. Abra **Otimizar PDF** e selecione o documento.
2. Informe a meta de tamanho.
3. Confira a tabela de páginas e a comparação visual.
4. Baixe o arquivo otimizado, se o resultado atender às suas necessidades.

O resultado usa o sufixo `_otimizado`. O aplicativo respeita um piso de leitura de 110 DPI e qualidade JPEG de 65%; por isso, nem sempre é possível atingir a meta.

### Extrair imagens

1. Abra **Extrair imagens** e selecione um ou mais PDFs.
2. Selecione **Extrair imagens** para iniciar a análise.
3. Confira os resultados por documento e página.
4. Baixe individualmente as imagens disponíveis.

Um mesmo recurso PDF reutilizado em mais de uma página é apresentado uma vez, com as páginas em que foi encontrado. Imagens que não puderem ser extraídas são identificadas, sem substituí-las por capturas da página.

## Compatibilidade e limitações

O uso é recomendado em uma versão atual do Google Chrome ou Microsoft Edge. Algumas operações dependem de recursos do navegador, como Web Workers, `createImageBitmap`, Canvas e as APIs de compressão/descompressão. Políticas corporativas ou configurações do navegador podem limitar workers locais ou downloads.

### Limitações gerais de PDFs

- PDFs assinados digitalmente são bloqueados ao dividir e juntar, pois reescrever o documento invalidaria a assinatura.
- Formulários XFA não são suportados para divisão e junção.
- Formulários comuns podem ser achatados ao dividir ou juntar, somente após confirmação; os campos deixam de ser editáveis.
- PDFs protegidos por senha de abertura podem ser processados após informar a senha e confirmar a autorização. O resultado é gravado sem criptografia; a senha permanece apenas na memória da página.
- Alguns recursos que o aplicativo não consegue preservar podem bloquear uma operação ou exigir confirmação para removê-los. O original não é alterado.
- Ao dividir e juntar, links internos podem ser removidos; links externos e anotações compatíveis são mantidos.
- A junção não recomprime as páginas. O tamanho final pode se aproximar da soma dos arquivos de origem.
- PDFs grandes ou com muitas páginas podem consumir bastante memória e demorar para processar.

### Limitações da extração de imagens

- JPEGs com filtro DCTDecode e sem parâmetros especiais podem ser exportados preservando os bytes originais, após validação pelo navegador.
- Imagens Flate de 8 bits em RGB ou tons de cinza podem ser reconstruídas como PNG. Essa reconstrução não preserva os bytes comprimidos originais.
- Máscaras, transparência (`SMask`), espaços de cor Indexed/CMYK ou especiais e filtros como JPEG 2000, JBIG2 e CCITT podem ser identificados como não suportados.
- JPEG com parâmetros especiais, imagens inline, recursos com dimensões fora dos limites seguros e estruturas não reconhecidas podem não ser extraídos.
- O suporte depende da estrutura real do PDF. Conseguir visualizar uma página não significa que todos os recursos de imagem possam ser exportados.

### Limitações da otimização

Otimizar reduz imagens JPEG e certos fluxos Flate RGB/cinza. A recompressão JPEG pode alterar detalhes; perfis ICC podem ser substituídos pelo padrão, o que pode afetar as cores. Confira a comparação antes/depois. Imagens com transparência, Indexed/CMYK, JPEG 2000, JBIG2 e CCITT não são reprocessadas. Fluxos compatíveis sem compressão podem ser compactados sem perdas.

## Catálogo de códigos de bloqueio

Quando uma operação não consegue interpretar ou reescrever um recurso com segurança, a mensagem mostra um identificador estável para diagnóstico e relato. O padrão é **`MÓDULO-FUNCIONALIDADE-NNN`**: módulo (`PDF`, `IMG`, `APP` para entrada geral ou `SYS` para infraestrutura), funcionalidade (`PAR` leitura/interpretação, `SPL` divisão, `MRG` junção, `OPT` otimização, `EXT` extração, `NEW` criação a partir de imagens, `INP` entrada ou `WOR` worker) e sequência numérica de três dígitos. O código identifica a causa; a mensagem contextualiza o arquivo e a ação. Códigos técnicos de fluxo, como cancelamento e limite de processamento, continuam separados deste catálogo.

| Código | Bloqueio identificado |
|---|---|
| `PDF-PAR-001` | Estrutura PDF ausente, truncada, inválida ou inconsistente, incluindo cabeçalho, referências e tabelas xref. |
| `PDF-PAR-002` | Sintaxe, filtro, preditor ou estrutura PDF ainda não interpretados pelo leitor local. |
| `PDF-PAR-003` | Método ou estrutura de criptografia não suportados. Os métodos descritos em [Limitações gerais de PDFs](#limitações-gerais-de-pdfs) continuam sujeitos a senha e autorização. |
| `PDF-SPL-001` | Divisão bloqueada porque um recurso do documento/página não pode ser preservado com segurança: por exemplo, tipo de anotação ou atributo de página não suportado, ou estrutura desconhecida. A mensagem identifica o recurso; recursos removíveis com consentimento não usam este bloqueio. |
| `PDF-SPL-002` | Divisão de PDF assinado bloqueada para não invalidar a assinatura. |
| `PDF-SPL-003` | Divisão de formulário XFA bloqueada porque o achatamento pode deixar páginas em branco. |
| `PDF-SPL-004` | Divisão bloqueada por referência entre páginas ou ao catálogo que não pode ser preservada na parte resultante. |
| `PDF-SPL-005` | Uma ou mais páginas, mesmo isoladas, excedem o limite por parte; uma página não é cortada entre arquivos. |
| `PDF-SPL-006` | A divisão recebeu arquivo que não é PDF ou quantidade diferente de exatamente um PDF. |
| `PDF-MRG-001` | Junção bloqueada porque um recurso do documento/página não pode ser preservado com segurança: por exemplo, tipo de anotação ou atributo de página não suportado, ou estrutura desconhecida. |
| `PDF-MRG-002` | Junção de PDF assinado bloqueada para não invalidar a assinatura. |
| `PDF-MRG-003` | Junção de formulário XFA bloqueada porque o achatamento pode deixar páginas em branco. |
| `PDF-MRG-004` | Junção bloqueada por camadas/conteúdo opcional, que não são preservados nessa operação. |
| `PDF-MRG-005` | Junção bloqueada por referência entre páginas ou ao catálogo que não pode ser preservada no documento resultante. |
| `PDF-MRG-006` | A seleção para junção contém arquivo que não é PDF. |
| `PDF-OPT-001` | Imagem com estrutura ou recurso extra que a otimização não reescreve. |
| `PDF-OPT-002` | Filtro ou formato da imagem não compatível com a otimização. |
| `PDF-OPT-003` | Profundidade de cor, espaço de cor ou parâmetros de decodificação não compatíveis. |
| `PDF-OPT-004` | Dimensões inválidas ou acima do limite seguro de pixels. |
| `PDF-OPT-005` | Imagem inline preservada no conteúdo da página, sem recompressão ou substituição individual. |
| `PDF-OPT-006` | A otimização recebeu arquivo que não é PDF ou quantidade diferente de exatamente um PDF. |
| `PDF-EXT-001` | Imagem com máscara ou transparência não exportável pelo extrator. |
| `PDF-EXT-002` | Filtro em cadeia ou formato de imagem não exportável. |
| `PDF-EXT-003` | Espaço/profundidade de cor ou parâmetros de predição não suportados para exportação. |
| `PDF-EXT-004` | Dimensões da imagem fora do limite seguro. |
| `PDF-EXT-005` | O navegador não oferece o decodificador/canvas necessário para validar ou reconstruir a imagem. |
| `PDF-EXT-006` | Dados da imagem não puderam ser decodificados, validados ou reconstruídos. |
| `PDF-EXT-007` | Imagem inline identificada, mas não exportável como recurso individual. |
| `PDF-EXT-008` | A seleção para extração contém arquivo que não é PDF. |
| `IMG-NEW-001` | O navegador não conseguiu decodificar a imagem selecionada para criar o PDF. |
| `IMG-NEW-002` | A criação de PDF recebeu arquivo que não é uma imagem aceita, por exemplo um PDF. Nenhum arquivo do lote é adicionado. |
| `APP-INP-001` | A entrada geral mistura formatos ou contém mais de um PDF quando a ferramenta ainda não foi escolhida. |
| `SYS-WOR-001` | Não foi possível criar/iniciar um worker local ou o navegador não oferece suporte/permissão necessária. |
| `SYS-WOR-002` | O worker criado falhou ao inicializar, executar ou comunicar localmente; nenhum resultado parcial é aceito. |

O aplicativo também mostra o identificador nos itens de imagem não suportados na otimização e extração. Use-o ao relatar o problema; não anexe documentos com informações pessoais.

## Privacidade e segurança

- Os PDFs e as imagens são lidos e processados no navegador; o aplicativo não envia os documentos para um serviço de processamento.
- A página não carrega bibliotecas, fontes ou imagens de terceiros.
- A preferência de tema e o estado de exibição inicial da ajuda podem ser guardados no armazenamento local do navegador. Os documentos selecionados não são salvos pelo aplicativo.
- Os relatos de problema são preparados como texto revisável. O GitHub só é aberto após a ação do usuário; revise e remova informações sensíveis antes de prosseguir.
- Nunca anexe documentos ou imagens que contenham informações privadas a uma issue pública.

## Arquitetura

O aplicativo é distribuído como uma página autocontida:

```text
index.html
├── Interface e estilos
├── Leitor e operações de PDF
└── Web Worker local para processamento

assets/
├── logo.svg
├── logo-dark.svg
└── icon.svg
```

Não há dependências de runtime ou etapas de compilação. O leitor de PDF é implementado no próprio projeto; as operações que usam worker executam em um Web Worker criado localmente pelo aplicativo.

## Relatar problemas

No menu lateral, selecione **Relatar problema ou sugerir** ou use **Reportar problema** nas mensagens aplicáveis. O formulário permite revisar e editar o título e a descrição antes de abrir o GitHub. Nenhuma issue é publicada automaticamente pelo aplicativo.

Para consultar mudanças entre versões, abra **Atualizações** no menu.

## Histórico de versões

| Versão | Alterações |
|---|---|
| **1.26.0** | Códigos específicos para arquivos incompatíveis em cada ferramenta e falhas de inicialização/execução dos workers; seleção de PDF no modo de imagens é rejeitada corretamente. |
| **1.25.0** | Catálogo de erros específicos para leitura e operações com PDF e imagens. |
| **1.24.0** | Tela **Atualizações**, com histórico por versão e filtros por funcionalidade. |
| **1.23.0** | Extração local de imagens incorporadas em PDFs, com resultados por documento/página e downloads individuais. |
| **1.22.3** | Cabeçalhos das ferramentas simplificados. |
| **1.22.2** | Trilho de etapas compacto, com etapas e status em uma linha. |
| **1.22.1** | Correção de alinhamento do trilho de etapas. |
| **1.22.0** | Cartões da página inicial, pop-ups, notificações e animações revisados. |
| **1.21.1** | Compatibilidade ampliada com metadados e estruturas adicionais em páginas PDF. |
| **1.21.0** | Relato de problemas e sugestões por formulário pré-preenchido do GitHub. |
| **1.20.0** | Temas claro, escuro e automático. |
| **1.19.0** | Otimização de imagens Flate/PNG compatíveis e compactação sem perdas de fluxos sem compressão. |
| **1.18.0** | Suporte a PDFs protegidos por senha, após confirmação do usuário. |
| **1.17.0** | Tratamento de formulários, assinaturas e arquivos XFA nas operações de PDF. |
| **1.16.0** | Preservação de estruturas ao otimizar, dividir e juntar PDFs. |
| **1.15.0** | Leitura ampliada de PDFs incrementais e reconstrução de tabelas de referência danificadas. |
| **1.14.0** | Compatibilidade ampliada e consentimento para remoção de recursos não preservados. |
| **1.13.0** | Indicador de etapas nas ferramentas. |
| **1.12.0** | Menu lateral, diálogos próprios, notificações em fila e cartões da página inicial. |
| **1.11.0** | Pré-visualização e reorganização de páginas na junção de PDFs. |
| **1.10.0** | Nova ferramenta para juntar PDFs sem recompressão. |
| **1.9.0** | Nova ferramenta para otimizar PDFs. |
| **1.7.0** | Novo layout com cabeçalho, navegação e cartões de ferramentas. |
| **1.6.0** | Divisão de PDFs grandes em partes sem recompressão. |
| **1.5.0** | Progresso e cancelamento durante a geração do PDF. |
| **1.4.0** | Confirmação para baixar PDFs acima do limite. |
| **1.3.0** | Ajuda integrada. |
| **1.2.0** | Revisão da área de trabalho e da pré-visualização. |
| **1.1.0** | Geração interna de PDF, preservação da ordem e ajuste ao limite. |

## Licença

Distribuído sob a licença [MIT](LICENSE).
