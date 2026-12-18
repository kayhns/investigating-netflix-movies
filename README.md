# Investigando filmes da Netflix dos anos 1990

**Autor:** Kayky Silva | **Projeto educacional:** DataCamp | **Conclusão:** 13/12/2026

**Ferramentas:** Python, pandas, Matplotlib e Jupyter Notebook.

## Objetivo

Investigar a distribuição da duração dos filmes lançados entre 1990 e 1999 e contar os títulos classificados como ação com menos de 90 minutos.

## Metodologia

1. Importação das bibliotecas e leitura do CSV.
2. Seleção dos registros do tipo `Movie` e dos anos de 1990 a 1999.
3. Construção de um histograma das durações.
4. Estimativa visual de 100 minutos registrada no notebook.
5. Contagem dos filmes de gênero `Action` com duração inferior a 90 minutos.

## Resultados

| Indicador | Resultado |
| --- | ---: |
| Filmes no recorte | 183 |
| Filmes de ação com menos de 90 minutos | 7 |
| Estimativa visual da duração | 100 min |
| Moda exata (verificação independente) | 94 min |

A estimativa visual não equivale à moda exata: o histograma agrupa valores em intervalos. A verificação independente não foi inserida no código original.

## Interpretação estatística

O estudo é uma análise exploratória de dados (EDA), de natureza descritiva. A unidade de análise é um registro de filme na base fornecida. A variável quantitativa de interesse é a duração em minutos; o ano de lançamento e o gênero são usados para delimitar o recorte.

### Como interpretar o histograma

O eixo horizontal representa a duração dos filmes e o eixo vertical representa a frequência de registros em cada intervalo. A altura de uma barra indica quantos filmes pertencem àquele intervalo, não quantos possuem exatamente a duração indicada no eixo. Por isso, a estimativa visual de 100 minutos e a moda exata de 94 minutos não são resultados contraditórios.

### Filmes de ação de curta duração

Os 7 registros encontrados satisfazem simultaneamente três condições: lançamento entre 1990 e 1999, duração estritamente inferior a 90 minutos e gênero exatamente igual a `Action`. Isso corresponde a aproximadamente 3,83% dos 183 filmes do recorte, não à proporção entre todos os filmes de ação. Esse último indicador exigiria outro denominador.

### Leitura do código

| Etapa | Recurso | Finalidade |
| --- | --- | --- |
| Importação | `pd.read_csv()` | Transformar o arquivo CSV em um DataFrame |
| Seleção | Indexação booleana | Excluir séries e delimitar o período |
| Visualização | `plt.hist()` | Observar a distribuição das durações |
| Estimativa | `duration = 100` | Registrar uma leitura visual, sem calcular a moda |
| Contagem | `len()` | Contar registros que satisfazem os filtros |

O [guia detalhado da análise](docs/project-notes.md) complementa o [notebook original](notebooks/investigating-netflix-movies-original.ipynb).

## Aplicação e aprendizado

O exercício demonstra um fluxo básico de análise quantitativa: transformar uma pergunta em critérios de seleção, visualizar uma variável e interpretar um resultado numérico. Essa lógica também é aplicável a estudos econômicos e financeiros, nos quais recortes temporais, segmentação e definição correta de denominadores são essenciais. O projeto não realiza uma análise econômica ou financeira propriamente dita.

Como possíveis extensões futuras, seria interessante investigar valores ausentes, duplicidades, sensibilidade à escolha dos intervalos do histograma e medidas como mediana e dispersão. Essas etapas não fazem parte do exercício executado.

## Organização e execução

- `notebooks/`: notebook original, preservado integralmente.
- `data/`: CSV original e versão localizada para consulta.
- `docs/`: notas, dicionário de dados e certificados.
- `assets/`: imagem do exercício.

Instale `pandas`, `matplotlib` e `jupyter` em seu ambiente Python. Copie `data/netflix_data.csv` e `assets/redpopcorn.jpg` para a pasta `notebooks/` antes de abrir o notebook no Jupyter. Use o CSV original para executar o código sem alterações. A versão em português é destinada à consulta; títulos, nomes próprios e sinopses originais foram mantidos.

## Limitações

Os resultados descrevem apenas a base fornecida na atividade, não todo o cinema dos anos 1990 nem o catálogo atual da Netflix. Os gêneros seguem a classificação da fonte.

## Origem e certificado

[Atividade DataCamp](https://www.datacamp.com/projects/1674) · [Comprovante de conclusão](https://www.datacamp.com/completed/statement-of-accomplishment/project/be8d9a0b-e8b3-49a0-9d01-00a4d50e1557)

## Direitos autorais

© 2026 Kayky Henrique Neiva e Silva. Todos os direitos reservados sobre as contribuições originais de sua autoria. Nenhuma licença de uso é concedida sobre essas contribuições. A reprodução, modificação e distribuição dependem de autorização do titular, ressalvadas as permissões legais e os termos aplicáveis do GitHub. Os materiais de terceiros permanecem sujeitos aos respectivos direitos e condições; consulte [Materiais de terceiros](docs/materiais-de-terceiros.md).

[Portfólio](https://kayhns.tech) · [LinkedIn](https://www.linkedin.com/in/kayky-neiva/) · [GitHub](https://github.com/kayhns)
