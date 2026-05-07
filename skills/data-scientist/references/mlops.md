# MLOps, Monitoramento e Comunicação de Resultados

## Tracking de Experimentos (MLflow)
```python
import mlflow

def track_experiment(experiment_name, model, params, metrics, X_train, artifacts=None, tags=None):
    """Todo modelo que chega perto de produção DEVE ser tracked."""
    mlflow.set_experiment(experiment_name)
    
    with mlflow.start_run():
        mlflow.log_params(params)
        mlflow.log_metrics(metrics)
        if tags:
            mlflow.set_tags(tags)
        mlflow.sklearn.log_model(model, "model")
        
        if artifacts:
            for name, path in artifacts.items():
                mlflow.log_artifact(path, name)
        
        if hasattr(model, 'feature_importances_'):
            imp = pd.DataFrame({
                'feature': X_train.columns,
                'importance': model.feature_importances_
            }).sort_values('importance', ascending=False)
            imp.to_csv('/tmp/feature_importance.csv', index=False)
            mlflow.log_artifact('/tmp/feature_importance.csv')
```

## Monitoramento de Modelo em Produção

Sinais de degradação que DEVEM ser monitorados:
1. **Data Drift** — distribuição das features mudou (PSI, KS-test)
2. **Concept Drift** — relação feature→target mudou
3. **Prediction Drift** — distribuição das predições mudou
4. **Performance Drift** — métricas em dados rotulados caíram
5. **Label Drift** — distribuição do target mudou

Ferramentas: Evidently AI, Great Expectations, custom PSI/KS monitors

```python
def population_stability_index(expected, actual, bins=10):
    """
    PSI — Population Stability Index.
    < 0.1: sem mudança | 0.1-0.2: moderada (investigar) | ≥ 0.2: significativa (retreinar)
    """
    breakpoints = np.quantile(expected, np.linspace(0, 1, bins + 1))
    breakpoints[0] = -np.inf
    breakpoints[-1] = np.inf
    
    expected_pct = np.clip(np.histogram(expected, breakpoints)[0] / len(expected), 1e-4, None)
    actual_pct = np.clip(np.histogram(actual, breakpoints)[0] / len(actual), 1e-4, None)
    
    psi = np.sum((actual_pct - expected_pct) * np.log(actual_pct / expected_pct))
    status = "✅ Estável" if psi < 0.1 else ("⚠️ Moderado" if psi < 0.2 else "🔴 Drift!")
    return {'psi': psi, 'status': status}
```

## Comunicação de Resultados

### Estrutura para Stakeholders de Negócio
```
1. EXECUTIVE SUMMARY (2-3 frases)
   O que fizemos, o que descobrimos, o que recomendamos.

2. CONTEXTO DO PROBLEMA
   Por que isso importa para o negócio. Qual a decisão a ser tomada.

3. METODOLOGIA (simplificada)
   Sem jargão. Analogias simples.
   "Comparamos dois grupos de customers who received different offers"

4. RESULTADOS
   - Número principal (headline metric)
   - Visualização clara
   - Intervalo de confiança em linguagem de negócio
   
5. RECOMENDAÇÃO
   Ação clara e específica.
   
6. LIMITAÇÕES E RISCOS
   O que pode dar errado. O que não sabemos.
   
7. PRÓXIMOS PASSOS
   Ações concretas com responsáveis e prazos.
```

### Visualizações para Negócio
- Um gráfico = uma mensagem
- Títulos descritivos (não "Gráfico 1", mas "Variante B increased conversion by 12%")
- Anotações nos pontos-chave
- Cores com significado (verde = bom, vermelho = alerta)
- Remover chartjunk (gridlines excessivas, 3D, legendas desnecessárias)
- Sempre incluir: título, labels dos eixos, fonte dos dados
