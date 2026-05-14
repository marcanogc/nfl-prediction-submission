# Previsão do Draft da NFL - Competição GCI World 2026

## 📊 Resultados

| Versão      | OOF AUC | Pontuação Pública |
|-------------|---------|-------------------|
| v13 (final) | 0.829   | -                 |
| v12         | 0.830   | 0.844             |
| v9          | 0.829   | 0.833             |

## 🎯Objetivo
- Pontuação alvo: ~0.88-0.90 (teto do conjunto de dados)
- Pontuação atual: ~0.8398

## 📁 Arquivos

### Código
- `nfl_v13.py` - Versão final com 20 seeds CatBoost

### Dados
- `train (3).csv` - Dados de treino (2781 linhas)
- `test (5).csv` - Dados de teste (696 linhas)

### Saída
- `submission_final.csv` - Previsões finais

## 🔧 Modelo

### Engenharia de Features
- **Missingness**: Sinais para cada teste não completado
- **Percentis de posição**: Ranking relativo por posição
- **Target encoding**: K-fold com suavização
- **Interações**: Posição×Atletismo, Escola×Atletismo

### Arquitetura
```
20 CatBoost (5 configs × 4 seeds)
4 seeds XGBoost
4 seeds LightGBM
↓
Blend (AUC ponderado)
↓
LR Stacking
↓
Pseudo-labeling (limiar 0.88)
↓
Ensemble Final
```

### Hiperparâmetros
- CV: 5-fold Estratificado
- CatBoost: profundidade 4-7, lr 0.03-0.06
- XGB/LGB: profundidade 4-5, lr 0.025

## 🚀 Uso

```bash
# Treinar o modelo
python nfl_v13.py

# Submissão gerada automaticamente
# Arquivo: submission_final.csv
```

## 📥 Download

```bash
https://raw.githubusercontent.com/marcanogc/nfl-prediction-submission/submission_final.csv
```

## 🔑 Sinais mais importantes

1. **Missingness** - Jogadores sem todos os testes
2. **Percentis de Posição+Ano** - Ranking no ano/posição
3. **Taxa da Escola** - Taxa de draft por escola
4. **Atletismo** - Pontuação composta de atributos

## 📝 Notas

- O conjunto de dados tem um teto de ~0.87-0.88 AUC
- Apenas posição = 0.59 AUC (baseline)
- Target encoding estrito (K-fold) para evitar vazamento
- Pseudo-labeling ajuda a empurrar um pouco mais alto

---
**Autor**: Gabriel Marcano
**Data**: Maio 2026