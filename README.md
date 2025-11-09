# Projeto: Amostragem e Distribuições Amostrais com Dados Reais

## Objetivo do Projeto
Este projeto tem como objetivo aplicar conceitos fundamentais de Estatística — **amostragem aleatória**, **viés de amostra**, **distribuição amostral** e **erro-padrão** — a um conjunto de dados real.  
A proposta é demonstrar, de forma prática, como o tamanho e a representatividade das amostras afetam as estimativas estatísticas, e como a variabilidade dessas estimativas pode ser quantificada e visualizada.

## Dataset Utilizado
O conjunto de dados escolhido foi o **[Students Performance in Exams](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)**, disponível no Kaggle.  

O dataset contém informações de 1.000 estudantes, incluindo:
- Gênero  
- Tipo de almoço  
- Participação em curso preparatório  
- Notas em **Matemática**, **Leitura** e **Escrita**

Essas variáveis permitem explorar diferenças entre grupos e compreender como diferentes estratégias de amostragem impactam as estatísticas obtidas.

## Principal Resultado

**Distribuição Amostral (Bootstrap)**  
   - Foram geradas 1.000 médias amostrais (n=50) via **bootstrap**.  
   - A distribuição das médias apresentou formato aproximadamente **normal**, mesmo que a variável original (nota em Matemática) não seja perfeitamente normal.  
   - O **erro-padrão** empírico obtido via bootstrap foi semelhante ao **erro-padrão teórico** calculado por \( s / \sqrt{n} \).

## Conclusões sobre Viés e Erro-Padrão

### O viés altera a estimativa da média
A amostra enviesada (por exemplo, apenas estudantes de um grupo específico) gerou uma média significativamente diferente da população.  
Isso demonstra que **a falta de representatividade pode distorcer conclusões estatísticas**, mesmo com tamanhos de amostra razoáveis.  
“Mais dados não compensam dados ruins” — a qualidade da amostra é mais importante que a quantidade.

### A variabilidade da média amostral é quantificada pelo erro-padrão
O **erro-padrão** mede o quanto a média de diferentes amostras tende a variar em torno da média populacional.  
Ele diminui conforme o tamanho da amostra aumenta, seguindo a relação inversa à raiz quadrada de n.

### Relação com o Teorema Central do Limite (TCL)
Mesmo quando a variável original não é normalmente distribuída, a **distribuição das médias amostrais** tende a uma forma **normal** conforme o número de amostras aumenta.  
O resultado do bootstrap mostrou exatamente esse comportamento:  
- A variável original tinha leve assimetria;  
- As médias amostrais formaram uma curva aproximadamente normal.  

Esse comportamento confirma empiricamente o **Teorema Central do Limite**, que é um dos pilares da inferência estatística.

## Tecnologias Utilizadas
- Python (pandas, numpy, matplotlib, seaborn)
- Jupyter Notebook
- Dataset do Kaggle

# ---
**Autor:** Miguel Antunes de Lima  
**Ano:** 2025  
**Área:** Estatística Aplicada e Ciência de Dados