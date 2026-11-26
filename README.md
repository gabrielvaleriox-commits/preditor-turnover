# Preditor de Turnover

Ferramenta web que identifica **os fatores que mais pesam nos desligamentos** e **os colaboradores com maior risco de sair**, a partir de uma planilha de RH (CSV ou Excel).

Projeto derivado do meu TCC no MBA, reescrito como Web App em **Google Apps Script**, com o modelo rodando 100% no navegador.

🔗 **Demonstração:** [abrir o app](https://script.google.com/macros/s/AKfycbwRGylTZgXykihcmeM2wV8Mo5uKFO-xVx1MLITIV2NfvqByHkK48PillJaX2C1hPccJ/exec)

![Tela inicial](docs/tela-inicial.png)

## O que ele faz

1. Recebe a base de colaboradores (CSV ou Excel) ou usa a base de exemplo.
2. Detecta automaticamente a coluna de desligamento, o valor que indica saída e a coluna de identificação.
3. Treina uma regressão logística e mostra:
   - as variáveis que mais aumentam ou reduzem o risco de saída;
   - o ranking dos colaboradores ativos com maior risco, com os principais fatores de cada um;
   - indicadores de qualidade do modelo (AUC, recall, precisão).
4. Exporta a lista completa de risco em CSV.

![Resultados](docs/resultados.png)

## Privacidade e boas práticas

- **Nenhum dado sai do navegador.** O arquivo é lido e processado no próprio computador do usuário, sem envio a servidor e sem armazenamento.
- **Variáveis sensíveis** (gênero, idade, estado civil, raça…) ficam fora do modelo por padrão, para reduzir viés e risco perante a LGPD.
- **Detecção de vazamento:** colunas que "entregam" o desfecho, como o motivo ou a data do desligamento, são removidas automaticamente (AUC univariado > 0,97).
- Colunas constantes, texto livre e linhas duplicadas por ID também são tratadas automaticamente.

## Modelo

| Item | Escolha |
|---|---|
| Algoritmo | Regressão logística (JavaScript puro, otimizador Adam, regularização L2) |
| Desbalanceamento | Pesos de classe balanceados (substitui o SMOTE do TCC) |
| Pré-processamento | Imputação pela mediana, one-hot encoding (até 15 níveis), padronização |
| Validação | Divisão estratificada 70/30; o modelo final é treinado na base completa |
| Importância | Coeficientes padronizados; fatores individuais = coeficiente × valor padronizado |
| Resultado na base de exemplo | AUC ≈ 0,81 |

No TCC, a regressão logística teve o melhor AUC em teste (0,76), à frente de Random Forest e XGBoost, o que motivou a escolha de um modelo simples e explicável.

## Limitações

- O modelo indica **tendências, não certezas**, e mostra **associações, não causas**.
- Ele só enxerga o que está na planilha: fatores como liderança, clima e mercado ficam de fora.
- Com poucos registros, ou poucos desligamentos, os resultados ficam instáveis.
- O score serve para **priorizar conversas** (entrevistas de permanência, revisão de carga, plano de carreira), nunca para decidir demissões.

## Estrutura

```
src/
├── Code.gs           # doGet() e include(), libera embed em iframe
├── Index.html        # interface + modelo (SheetJS via CDN para ler CSV/Excel)
├── DemoData.html     # base de exemplo embutida (IBM HR Attrition, traduzida)
└── appsscript.json   # manifesto do Web App
```

## Como publicar

**Pelo editor:** crie um projeto em [script.google.com](https://script.google.com), copie os arquivos de `src/` (`Index` e `DemoData` como arquivos HTML) e vá em **Implantar → Nova implantação → App da Web**, com *Executar como: Eu* e *Acesso: Qualquer pessoa*.

**Com [clasp](https://github.com/google/clasp):**

```bash
npm i -g @google/clasp
clasp login
clasp create --type webapp --title "Preditor de Turnover" --rootDir src
clasp push
clasp deploy
```

Para embutir em um site: `<iframe src="URL_DO_APP" width="100%" height="1600" style="border:0"></iframe>`

## Créditos

- Base de exemplo: *IBM HR Analytics Employee Attrition & Performance* (base fictícia criada por cientistas de dados da IBM, disponível no Kaggle), traduzida para português.
- Leitura de planilhas: [SheetJS](https://sheetjs.com).

## Autor

**Gabriel Valério** · [LinkedIn](https://www.linkedin.com/in/gabriel-valerio) · [Valério Analytics](https://valerio-analytics.com.br/)
