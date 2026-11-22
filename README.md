# lmht-delegua

Serializador de [LMHT](https://github.com/DesignLiquido/LMHT) para HTML, escrito em Delégua e compatível com Pacoteca.

## Estrutura do pacote

- Ponto de entrada: `fontes/lmht_serializador.delegua`
- Pipeline:
  - `fontes/lexador/lexador_lmht.delegua`
  - `fontes/avaliador-sintatico/avaliador_sintatico_lmht.delegua`
  - `fontes/tradutores/tradutor_html.delegua`
- Metadados Pacoteca: `pacoteca.jsonc`

## API

- `converter_lmht_para_html(codigo_lmht)`  
  Retorna o texto HTML resultante da conversão.

- `serializar_lmht_para_html(codigo_lmht)`  
  Alias de `converter_lmht_para_html`.

## Cobertura atual de tradução

Além da estrutura básica (`lmht`, `cabeca`, `corpo`), o tradutor cobre um conjunto ampliado de estruturas LMHT, incluindo:

- Estruturas semânticas: `cabecalho`, `rodape`, `principal`, `secao`, `artigo`, `aparte`, `navegacao`;
- Estruturas semânticas: `cabecalho`, `rodape`, `principal`, `secao`, `artigo`, `aparte`, `navegacao`, `endereco`, `modal`, `invisivel`;
- Texto: `titulo1` a `titulo6`, `paragrafo`, `negrito`, `italico`, `codigo`, `citacao`, `citar`, `abreviacao`, `sublinhado`, `riscado`, `sobrescrito`, `subscrito`, `marca`;
- Listas e tabela: `lista-simples`, `lista-numerada`, `item-lista`, `lista-definicoes`, `termo`, `definicao`, `lista-pesquisavel`, `tabela`, `cabeca-tabela`, `corpo-tabela`, `linha`, `celula`;
- Formulário: `formulario`, `campos`, `campo`, `area-texto`, `botao`, `selecao`, `opcao`, `grupo-opcoes`, `etiqueta`;
- Mídia e recursos: `imagem`, `audio`, `video`, `subpagina`, `canvas`, `recurso`, `objeto`, `mapa`, `base-ligacoes`, `meta`;
- Outras: `detalhes`, `sumario`, `divisao`, `envelope-texto`, `figura`, `descricao`, `grupo-titulos`, `escatel`, `exemplo`, `resultado`, `texto-pequeno`, `quebra-linha`, `quebra-linha-oportuna`, `linha-horizontal`, `sem-script`, `dados`, `tempo`, `teclado`.

## Exemplo de uso com importação Pacoteca

```delegua
importar { serializar_lmht_para_html } de "lmht"

var lmht = "<lmht><cabeça><título>Exemplo</título></cabeça><corpo><titulo1>Olá</titulo1></corpo></lmht>"
var html = serializar_lmht_para_html(lmht)

escreva(html)
```

## Validação local

Arquivo de testes: `testes/serializador.teste.delegua`.

Execução da suíte (padrão Delégua, via `delegua-node`):

```powershell
node D:\Delegua\delegua-node\dist\execucao.js testar
```

A suíte inclui uma matriz de especificação (`testes/serializador.teste.delegua`) que valida cobertura de **139 estruturas extraídas do `lmht.xslt`** (incluindo variantes acentuadas e casos reservados/contextuais).
