| № | Метрика | Теоретическая часть | Практическая часть |
|---|---|---|---|
| 1 | TTFB(TimeToFirstByte) |  | 364 ms |
| 2 | DOMContentLoaded | | 2.88 s |
| 3 | LoadEvent | | 8.79 s |
| 4 | FCP(FirstContentfulPaint) | | 1.39 ms |
| 5 | LCP(LargestContentfulPaint) | | 3.14 s |
| 6 | ~~FID(FirstInputDelay)~~<BR/>INP — Interaction to Next Paint | | 131 ms |
| 7 | CLS(CumulativeLayoutShift) | | 0.00 |
| 8 | Всегозапросов | | 172 |

FID официально устарела (в 2024 году Google заменил её на INP — Interaction to Next Paint). Поэтому в интерфейсе DevTools ее нет!

1. TTFB(TimeToFirstByte)

![](screens/05-ttfb.png)

2. DOMContentLoaded

![](screens/05-DOMContentLoaded.png)

3. LoadEvent

![](screens/05-LoadEvent.png)

4. FCP(FirstContentfulPaint)

![](screens/05-fcp.png)

5. LCP(LargestContentfulPaint)

![](screens/05-lcp.png)

6. ~~FID(FirstInputDelay)~~  INP (Interaction to Next Paint)

![](screens/05-inp.png)

7. CLS(CumulativeLayoutShift)

![](screens/05-cls.png)

8. Всегозапросов

![](screens/05-total_requests.png)


| № | Метрика | Теоретическая часть | Практическая часть |
|---|---|---|---|
| 1 | Performancescore | | 27 |
| 2 | FirstContentfulPaint(FCP) | | 5.4 s |
| 3 | LargestContentfulPaint(LCP) | | 14.5 s |
| 4 | SpeedIndex | | 9.5 s |
| 5 | TimetoInteractive(TTI) | |  |
| 6 | TotalBlockingTime(TBT) | | 5.150 ms |
| 7 | CumulativeLayoutShift(CLS) | | 0 |
| 8 | AccessibilityScore | | 74 |
| 9 | BestPracticesScore | | 92 |
| 10 | SEOScore | | 92 |
| 11 | FirstCPUIdle | | |
| 12 | MaxPotentialFirstInputDelay | | |
| 13 | TimetoFirstByte(TTFB) | | |
| 14 | ServerResponceTime | | |
| 15 | FirstMeaningfulPaint(FMP) | | |
| 16 | InteractiveElementsReady | | |
| 17 | JavaScriptExecutionTime | | |
| 18 | TotalPageSize | | |
| 19 | NumberofRequests | | |
| 20 | Render-BlockingResources | | |


![](screens/05-lighthouse.png)

[Данные отчета lighthouse](data/www.citilink.ru-20261209T120021.json)
