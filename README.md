# Desafio 02 — Central de atendimento: chat ou telefone?

<!--
DEPOIS DE CRIAR O REPOSITÓRIO NO GITHUB:
1) Troque SEU-USUARIO e NOME-DO-REPOSITORIO abaixo.
2) Apague as linhas "<!--" e "-->" que envolvem o botão para ele aparecer.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SEU-USUARIO/NOME-DO-REPOSITORIO/blob/main/desafio02_central_atendimento.ipynb)
-->

> Base **fictícia** de atendimentos de uma central de loja (chat e telefone), de setembro e outubro de 2026, fornecida pela trilha.

**Equipe:** Ruan Patrick Diniz

## Perguntas

1. Em quais **turnos e dias da semana** a central recebe mais atendimentos? *(para escalar a equipe)*
2. Quais são os **motivos de contato mais comuns**, e algum deles demora mais? *(para priorizar a redução de contatos)*
3. O atendimento por **chat é mais rápido** que o por **telefone**? *(teste de hipótese; para decidir se vale incentivar o chat)*

## Principais conclusões

- **A tarde concentra 45% dos atendimentos** (226 de 500). O domingo é o dia mais fraco: 6,6 atendimentos por dia, contra 8,2 de média geral.
- **Entrega (29%) e Cobrança (24%)** somam mais da metade dos contatos. O tempo de atendimento não muda de forma significativa por motivo (valor-p ≈ 0,18).
- **O chat é 4,9 minutos mais rápido que o telefone** (14,0 contra 18,9 min; cerca de 26% menos; IC de 95%: 4,0 a 5,9 min). Teste t de Welch, valor-p < 0,001. O resultado se mantém com teste não paramétrico e com os valores extremos incluídos.
- **Mas o chat resolve menos no primeiro contato**: 75,5% contra 84,8% no telefone (valor-p ≈ 0,014). A nota do cliente é praticamente igual nos dois canais (4,19 contra 4,18).

## Como a base foi tratada

| Problema | Tratamento |
|---|---|
| 8 linhas duplicadas | removidas (sobram 500 atendimentos) |
| `canal` com `chat` e `telefone ` (espaço no final) | padronizado |
| `motivo` com `cobranca` e `troca` | corrigido para `Cobrança` e `Troca/Devolução` |
| 15 datas em formato `aaaa-mm-dd` misturadas com `dd/mm/aaaa` | convertidas para data |
| 7 tempos ausentes | mantidos como ausentes; fora das análises de tempo |
| 60 notas ausentes (12%) | mantidas como ausentes; nota analisada só entre quem avaliou |
| 3 tempos extremos (129, 150 e 168 min) | marcados como suspeitos em uma coluna separada; teste feito com e sem eles |

## Arquivos

- `desafio02_central_atendimento.ipynb`: notebook com a análise completa, executado e comentado
- `dados/central_atendimento_original.csv`: base original, **sem alterações**
- `dados/central_atendimento_tratado.csv`: base depois da limpeza (gerada pelo notebook)
- `requirements.txt`: bibliotecas necessárias para rodar o notebook

## Como rodar

### Só para ver

Clique em `desafio02_central_atendimento.ipynb` aqui no GitHub. O notebook aparece com todas as tabelas e gráficos, sem instalar nada.

### No seu computador

Você precisa do [Python](https://www.python.org/downloads/) 3.10 ou mais novo.

1. Baixe o repositório (botão **Code → Download ZIP**, e descompacte) ou use:

   ```
   git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
   ```

2. Abra o terminal **dentro da pasta do projeto** e instale as bibliotecas:

   ```
   pip install -r requirements.txt
   ```

3. Abra o Jupyter:

   ```
   python -m jupyter lab
   ```

4. Clique em `desafio02_central_atendimento.ipynb` e use **Run → Restart Kernel and Run All Cells**.

> O notebook precisa ficar na mesma pasta que a pasta `dados/`. Se mover o `.ipynb` sozinho, ele não encontra a base.

### No Google Colab (sem instalar nada)

Em uma célula nova, no começo de um notebook do Colab, rode:

```
!git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
%cd NOME-DO-REPOSITORIO
```

Depois abra `desafio02_central_atendimento.ipynb` e use **Ambiente de execução → Executar tudo**.
