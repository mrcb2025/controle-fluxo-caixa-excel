![Banner do Projeto](banner.jpg)

# 💰 Controle de Fluxo de Caixa (Excel)

![Ferramenta](https://img.shields.io/badge/FERRAMENTA-EXCEL-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Area](https://img.shields.io/badge/AREA-GEST%C3%83O%20FINANCEIRA-0F172A?style=flat-square)
![Status](https://img.shields.io/badge/STATUS-CONCLU%C3%8DDO-D4AF37?style=flat-square)

Planilha estruturada em **Excel** para registro de entradas e saídas, acompanhamento de saldo e visualização gerencial do fluxo de caixa.

---

## 📊 Estrutura da Planilha

- **Lançamentos / Movimentações:** registro de datas, descrições, categorias, tipos (*Entrada* / *Saída*) e valores.
- **Resumo / Dashboard:** consolidação dos totais de entradas, saídas, saldo acumulado e gráficos para leitura rápida.

---

## 🧮 Principais Fórmulas e Recursos

- Consolidação condicional de valores por categoria e tipo de movimentação (`SOMASES`).
- Cálculo de saldo mensal e acumulado.
- Gráficos e formatação visual para facilitar o acompanhamento financeiro.

---

## 🛠️ Como Usar na Prática

1. **Padronize as bases em `Categorias`:** confira ou ajuste as listas de categorias de entrada e saída, tipos e status antes de iniciar novos registros.
2. **Registre as movimentações em `Lancamentos`:** informe **Data**, **Categoria**, **Descrição**, **Valor** e **Status** (*Recebido*, *A Receber*, *Pago* ou *A Pagar*). As colunas de **Tipo**, **Leitura Gerencial** e **Mês** são calculadas automaticamente.
3. **Analise os indicadores em `Painel_Resumo`:** acompanhe o realizado, os valores pendentes (*A Receber* / *A Pagar*), o detalhamento por categoria e a evolução mensal com saldo acumulado.
4. **Consulte a visão executiva em `Fluxo_Caixa_Profissional`:** utilize a aba executiva para uma leitura rápida dos principais saldos e pendências do caixa.

---

## 🛡️ Prevenção de Erros e Integridade dos Dados

Para evitar lançamentos inconsistentes ou distorções nos saldos de entradas e saídas, a aba `Lancamentos` conta com:

- **Listas suspensas de padronização:** limitam o preenchimento de **Categoria** e **Status** às opções cadastradas, reduzindo erros de digitação.
- **Sinalização `"Verificar"` no campo `Tipo`:** identifica automaticamente categorias não reconhecidas nas bases de entrada ou saída.
- **Alerta visual de inconsistência (`Tipo` vs. `Status`):** destaca combinações incompatíveis (como *Entrada* com status de pagamento ou *Saída* com status de recebimento) para correção rápida.
- **Destaques visuais por `Leitura Gerencial`:** diferenciam por cor os lançamentos *Realizado*, *Previsão* e *Pendente*.

---

## 👩‍💼 Autoria

<p align="center">
  <img src="logo-mrcb.png" alt="Logo MRCB" width="140">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AUTORIA-MRCB-0F172A?style=flat-square" alt="Autoria MRCB"><br>
  <em>Consultora e Analista de Inteligência Jurídica | Dados & Estratégia</em>
</p>