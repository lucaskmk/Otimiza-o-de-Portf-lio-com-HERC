# Portfolio Optimization with HERC

*[Leia em português](#português)*

Does a hierarchical allocator protect capital better than splitting it equally? This study backtests **Hierarchical Equal Risk Contribution (HERC)** on 36 US stocks from 6 sectors, 2020–2023, against equal weight and buy & hold.

**Short answer:** HERC lowered volatility and drawdown compared with equal weight on the same signal, but equal weight had the higher return *and* the higher Sharpe ratio.

![Cumulative return](images/cumulative-return.png)

## Results

Full period, no transaction costs, 5% annual risk-free rate:

| Metric | HERC | Equal weight | Buy & hold |
|---|---|---|---|
| CAGR | 22.2% | **27.0%** | 17.6% |
| Annual volatility | **18.0%** | 20.9% | 23.7% |
| Sharpe | 1.02 | **1.11** | 0.59 |
| Sortino | 1.52 | **1.66** | 0.72 |
| Max drawdown | **-14.9%** | -20.6% | -37.5% |
| Calmar | **1.49** | 1.31 | 0.47 |

- HERC and equal weight share the same entry signal, so the gap between them comes from the allocator.
- Across 4 linkage methods, 6 cluster counts and 3 signal windows, HERC's Sharpe stayed between 0.84 and 1.12.

![Drawdown](images/drawdown.png)

## How it works

1. **Signal:** Bollinger Bands (20 days, 2 standard deviations) select the stocks with an active buy signal.
2. **Clustering:** correlations of the last 60 days become distances, `d = √(½(1−ρ))`, and Ward linkage groups the stocks.
3. **Weights:** inverse variance inside each cluster, inverse volatility between clusters.
4. **Rebalance:** monthly, long-only.

This is a simplified HERC. Raffinot (2018) picks the number of clusters with the Gap index and splits risk down the dendrogram; here the count is `√(N/2)` and the risk is split across clusters in one step.

## Limitations

- **The buy & hold drawdown is not a fair comparison.** The strategies sit in cash during the 60-day warm-up, which covers the COVID crash of March 2020. Most of the -37.5% happened before they started investing.
- Volatility, Sharpe and Sortino skip the days in cash, which flatters the strategies.
- No transaction costs or slippage.
- The 36 stocks are large companies chosen in hindsight, so there is survivorship bias.
- Four years and one market are not enough to claim that the result generalizes.

## Files

| File | Content |
|---|---|
| `aps2_herc.ipynb` | Main study: HERC, benchmarks, risk metrics and sensitivity tests |
| `projeto_backtest.ipynb` | Earlier exercise: Bollinger Bands on 6 tech stocks, then Bollinger + Markowitz. The combined strategy averages daily returns in each period instead of compounding them, so its total return is not comparable with the others |
| `HERC_apresentacao.pptx` | Slides (Portuguese): from Markowitz to HRP, HCAA and HERC |

## Run it

```bash
pip install yfinance "pandas>=2.2" numpy matplotlib scipy jupyter
jupyter notebook aps2_herc.ipynb
```

Prices come from Yahoo Finance at run time, so small differences from the numbers above are expected.

## References

- López de Prado, M. (2016). *Building Diversified Portfolios that Outperform Out-of-Sample.*
- Raffinot, T. (2018). *The Hierarchical Equal Risk Contribution Portfolio.*

Coursework, for study purposes. Not investment advice.

---

## Português

Um alocador hierárquico protege melhor o capital do que dividir tudo em partes iguais? Este estudo testa o **HERC (Hierarchical Equal Risk Contribution)** em 36 ações americanas de 6 setores, de 2020 a 2023, contra pesos iguais e buy & hold.

**Resposta curta:** com o mesmo sinal de entrada, o HERC teve menos volatilidade e queda máxima menor que pesos iguais (-14,9% contra -20,6%), mas pesos iguais renderam mais (27,0% ao ano contra 22,2%) e tiveram Sharpe maior (1,11 contra 1,02).

**Como funciona:** Bandas de Bollinger escolhem as ações com sinal de compra; a correlação dos últimos 60 dias vira distância e agrupa as ações; o peso é o inverso da variância dentro de cada grupo e o inverso da volatilidade entre os grupos. Rebalanceamento mensal, sem venda a descoberto.

**Limitações principais:**

- A queda de -37,5% do buy & hold não é uma comparação justa: as estratégias ficam em caixa nos primeiros 60 dias, que incluem a queda da COVID em março de 2020.
- Volatilidade, Sharpe e Sortino ignoram os dias em caixa, o que favorece as estratégias.
- Não há custos de transação, e as ações foram escolhidas já sabendo que são grandes empresas.

Para rodar, use os comandos da seção [Run it](#run-it). Trabalho acadêmico, não é recomendação de investimento.
