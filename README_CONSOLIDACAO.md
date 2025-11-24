# Consolidação de Arquivos de Evidências

Este projeto contém um notebook Jupyter para consolidar arquivos de evidências de múltiplas empresas em um único arquivo CSV.

## 📋 O que o notebook faz

1. **Localiza arquivos** com o padrão `Análise evidências - [Nome Empresa].xlsx` (ou `.csv`)
2. **Lê todos os arquivos** encontrados, incluindo múltiplas abas de Excel
3. **Consolida os dados** mantendo TODAS as colunas de TODOS os arquivos
4. **Adiciona coluna** "Nome da Investida" com o nome da empresa extraído do nome do arquivo
5. **Valida os dados** identificando:
   - Linhas vazias
   - Valores nulos
   - Duplicatas
   - Problemas de formatação
   - Inconsistências
6. **Salva** tudo em um arquivo CSV consolidado
7. **Gera relatório** completo do processo

## 🚀 Como usar

### Pré-requisitos

Instale as bibliotecas necessárias:

```bash
pip install pandas openpyxl xlrd
```

### Passo a passo

1. **Coloque os arquivos** com padrão `Análise evidências - [Nome Empresa].xlsx` no mesmo diretório do notebook (ou ajuste o caminho na configuração)

2. **Abra o notebook**:
   ```bash
   jupyter notebook consolidar_evidencias.ipynb
   ```

3. **Execute todas as células** (Cell > Run All) ou execute célula por célula

4. **Verifique o resultado**:
   - Arquivo gerado: `evidencias_consolidadas.csv`
   - Revise o relatório de validação no notebook
   - Analise as estatísticas apresentadas

## 📁 Estrutura do notebook

### Seções principais:

1. **Configurações** - Defina o diretório e padrão dos arquivos
2. **Localizar Arquivos** - Lista todos os arquivos encontrados
3. **Extrair Nome da Empresa** - Função para extrair o nome do arquivo
4. **Ler e Consolidar** - Processa todos os arquivos
5. **Análise de Colunas** - Mostra quais colunas existem em cada arquivo
6. **Consolidação** - Une todos os dados
7. **Validação** - Verifica problemas e inconsistências
8. **Salvar** - Gera o arquivo CSV consolidado
9. **Relatório Final** - Resume todo o processo
10. **Análise Adicional** - Célula para análises customizadas

## ⚙️ Configurações

No início do notebook, você pode ajustar:

```python
DIRETORIO_DADOS = '.'  # Diretório onde estão os arquivos
PADRAO_ARQUIVO = 'Análise evidências - *.xlsx'
ARQUIVO_SAIDA = 'evidencias_consolidadas.csv'
```

## 📊 Características importantes

### Manutenção de todas as colunas

O notebook usa `pd.concat` com `sort=False` para garantir que:
- Colunas que existem em alguns arquivos mas não em outros são mantidas
- Valores ausentes são preenchidos com NaN
- Nenhuma informação é perdida

### Nome da empresa

O nome é extraído automaticamente do padrão:
- `Análise evidências - Empresa ABC.xlsx` → "Empresa ABC"
- `Análise evidências - XYZ Ltda.csv` → "XYZ Ltda"

### Validações

O notebook identifica:
- ✓ Linhas completamente vazias
- ✓ Valores nulos por coluna (com percentuais)
- ✓ Linhas duplicadas
- ✓ Tipos de dados inconsistentes
- ✓ Colunas sem nome (Unnamed)
- ✓ Colunas muito vazias (>80% nulos)

## 📝 Exemplo de uso

Se você tiver estes arquivos:
```
Análise evidências - Empresa A.xlsx
Análise evidências - Empresa B.xlsx
Análise evidências - Empresa C.csv
```

O notebook irá:
1. Ler todos os 3 arquivos
2. Consolidar todas as planilhas
3. Adicionar coluna "Nome da Investida" com valores: "Empresa A", "Empresa B", "Empresa C"
4. Salvar em `evidencias_consolidadas.csv`

## 🔍 Validação dos dados

Após a consolidação, o notebook mostra:

```
VALIDAÇÃO DOS DADOS
=============================================================

✓ Sem linhas completamente vazias

Valores nulos por coluna:
  3 colunas com valores nulos:
    - Coluna_X: 150 (15.0%)
    - Coluna_Y: 50 (5.0%)
    - Coluna_Z: 800 (80.0%)

Verificação de duplicatas:
  ⚠️  5 linhas duplicadas

Tipos de dados:
  - object: 15 colunas
  - int64: 5 colunas
  - float64: 3 colunas

RESUMO DA VALIDAÇÃO
=============================================================
Problemas encontrados:
  ⚠️  5 linhas duplicadas encontradas
  ⚠️  1 colunas com mais de 80% de valores nulos
```

## 📤 Arquivo de saída

O arquivo `evidencias_consolidadas.csv` contém:
- Todas as colunas de todos os arquivos de entrada
- Coluna adicional "Nome da Investida"
- Encoding UTF-8 com BOM (compatível com Excel)
- Todas as linhas de todos os arquivos

## 💡 Dicas

1. **Múltiplas abas**: Se um arquivo Excel tiver múltiplas abas, todas serão consolidadas
2. **Diferentes formatos**: O notebook aceita tanto `.xlsx` quanto `.csv`
3. **Colunas diferentes**: Não há problema se os arquivos tiverem colunas diferentes
4. **Análises customizadas**: Use a última célula para fazer análises adicionais

## ⚠️ Troubleshooting

### "Nenhum arquivo encontrado"
- Verifique se os arquivos estão no diretório correto
- Confirme que os nomes seguem o padrão exato
- Ajuste o caminho em `DIRETORIO_DADOS`

### "Erro ao ler arquivo"
- Verifique se o arquivo não está corrompido
- Certifique-se de que tem as bibliotecas instaladas
- Tente abrir o arquivo no Excel para confirmar que está válido

### "Colunas Unnamed"
- Isso indica colunas sem cabeçalho nos arquivos originais
- Revise os arquivos Excel para adicionar nomes às colunas

## 📞 Suporte

Para dúvidas ou problemas:
1. Revise as mensagens de erro no notebook
2. Verifique a seção de validação
3. Analise o relatório final

## 🎯 Próximos passos

Após consolidar os dados, você pode:
- Importar o CSV em ferramentas de análise (Excel, Power BI, etc.)
- Fazer análises estatísticas
- Criar visualizações
- Gerar relatórios

---

**Nota**: O notebook mantém todas as variáveis em memória, permitindo análises adicionais após a execução principal.
