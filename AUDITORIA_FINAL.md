# Auditoria dos notebooks e relatório

## Estado da validação

| Verificação | Evidência na execução enviada |
|---|---|
| NB00 | Outputs históricos disponíveis, mas 37 células de código sem execution_count; execução limpa desta versão não demonstrada. |
| NB01_1 | 726/726 jogos processados, sem falhas; dois jogos adiados da Liga F identificados e excluídos da janela H1; população final 177; um caso cruza o limiar de 450 min. |
| NB01_2 | Chronological split PASS; população masculina 328. |
| NB02_1/02_2 | 177 × 18 e 328 × 18; oito features comuns; ausência de missing/duplicados nos controlos finais. |
| NB03 | 53 100 linhas OOF (incluindo os dois baselines); quotas/cobertura aprovadas. |
| NB04 | Cobertura completa; top 10% = 18, top 20% = 36. |
| NB05 | 31 860 predições dos modelos; 84 960 contribuições SHAP; 4 800 coeficientes; diferença máxima NB03–NB05 2.22e-16; membership NB04–NB05 PASS. |
| NB06 | AUC logística 0.6066, LightGBM 0.6330; permutação alinhada 5×20, 200 permutações, p=0.004975. |
| Integridade | Células de código e outputs preservados integralmente; sintaxe Python verificada; não existem outputs de erro nas nove versões enviadas. |

## Alterações de documentação

- NB00: clarificação da proveniência histórica.
- NB01_1: distinção entre auditoria anterior e posterior à correção temporal; limiares finais 230/177/120 em vez de 230/178/122; clarificação do caso individual.
- NB01_2: ressalvas na comparação de posições e critérios de seleção.
- NB02_1: 158 FW e 19 AM; ressalva sobre a medição do relógio e a estabilidade de per-90.
- NB02_2: compatibilidade estrutural não equivale a equivalência de medição; distinguir análises realizadas de sensibilidades propostas.
- NB03: OLS foi acrescentado após as experiências iniciais; interpretação dos baselines, limites das comparações emparelhadas e sementes distintas da RQ3; retirado checklist redundante. Os resultados emparelhados LightGBM são calculados, mas as tabelas não foram exibidas na execução arquivada; não se preservaram afirmações numéricas de IC sem evidência visível.
- NB04: corrigidas percentagens e interpretação da relevância, estabilidade da qualidade vs composição; removida conclusão duplicada.
- NB05: xG dominante nos três modelos, mas ranking de importância não é mais estável nos lineares; distinguir importância global, contributo local e composição; Amanda melhora de 143.5 para 53.3 sem implicar entrada na shortlist; removida recapitulação repetida.
- NB06: removidas instruções obsoletas de nova execução do teste; p corrigido, hipótese de permutabilidade e ressalvas explicitadas.

## Valores principais confrontados com os outputs

- RQ1: LightGBM MAE 0.1493 → 0.1541; Spearman 0.5529 → 0.4913. OLS/Ridge MAE ~0.1383–0.1400; Persistence MAE 0.1453 e Spearman 0.6021. A persistência é um benchmark forte (supera LightGBM).
- RQ2: Jaccard top 10% (100% vs 0%) LightGBM 0.3091, OLS 0.6140, Ridge 0.6218; top 20% 0.4412, 0.6129, 0.6168, respetivamente. Persistence NDCG ~0.796/0.821. Nenhuma melhoria monotónica de qualidade demonstrada.
- RQ3: MAE/Spearman male-only 0.1433/0.5722; female-only 0.1552/0.4987; pooled blind 0.1442/0.5743; pooled aware 0.1453/0.5708.
- NB05: correlação de ranks das importâncias 0%–100% = 0.2381 LightGBM, 0.1667 OLS e Ridge; xG primeiro em todas as condições. Amanda: mean rank 143.5→53.3; SHAP médio key passes 0.02364→0.12657, final-third passes 0.00856→0.08527.
- NB06: AUC 0.6066 e 0.6330; média nula 0.5020; zero permutações atingiram a estatística observada; p=1/201.

## Limites e próximos passos

Esta auditoria confrontou código e outputs guardados. Não equivale a uma reexecução independente: faltam nesta entrega os dados de treino finais, caches e CSV externos, bem como um lock exato do ambiente. NB00 pode ser reexecutado se se pretende comprovar integralmente a pipeline desde o início. As verificações NB05 e NB06 guardadas constituem evidência da execução enviada. As análises de sensibilidade opcionais (exclusão NWSL, harmonização posicional e relógio) continuam por realizar; o relatório não as apresenta como concluídas.

O relatório foi atualizado sem modificar o desenho experimental ou resultados. Mantém as referências, template, nomes das figuras, título e afiliação, mas não foi possível compilar o documento final: o ZIP não inclui references.bib nem os PDFs originais e a classe revtex4-1 não está instalada no ambiente de auditoria. As referências externas não foram novamente verificadas. No Overleaf, compilar e controlar o limite de páginas e a posição das figuras/tabelas. Usar os PDFs acabados de gerar pelos NB03/NB04 (não as imagens incorporadas aqui como substituto para alta resolução).

A revisão deixa claro que a representação feminina não melhorou consistentemente a qualidade agregada, mas alterou prioridades de scouting; isso não prova injustiça nem que treinar exclusivamente em dados femininos seja melhor. Gender e provider coincidem perfeitamente. A validação é retrospectiva por jogador, condicionada ao tempo de jogo futuro; as repetições CV não são amostras independentes da população.
