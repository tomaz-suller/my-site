+++
title = 'Bachelor Thesis (pt-br)'
date = 2026-12-02T03:12:50-03:00
draft = true
+++

**Tema:** Avaliação de Mecanismos para Aprimoramento de Estimativa de Profundidade por meio de Fusão de Sensores em Robôs Móveis

**Autor:** Tomaz Maia Suller — **Orientador:** Prof. Dr. Bruno de Carvalho Albertini
*Departamento de Engenharia de Computação e Sistemas Digitais (PCS), Escola Politécnica da USP — 2026*

## Contexto e Motivação

Robôs móveis dependem de estimativas densas e confiáveis de distância para navegação e percepção de obstáculos. Embora sensores LiDAR 3D ofereçam alta precisão volumétrica, seu custo, peso e consumo os tornam inviáveis em plataformas compactas. Uma alternativa acessível combina um **LiDAR 2D** — preciso metricamente, mas restrito a um único plano — a uma **câmera RGB-D**, que fornece fotografia e mapa denso de profundidade, porém sujeito a ruído crescente com a distância e lacunas em superfícies escuras, reflexivas ou transparentes.

Combinar esses sinais em um único mapa denso sobre a grade da imagem configura o problema de **completamento de profundidade** (*depth completion*). Avaliar tais métodos com rigor exige ainda uma referência métrica independente (*ground truth*), já que nenhum dos sensores fundidos pode avaliar a si mesmo sem viés.

## Objetivos

- Desenvolver um protocolo e um mecanismo *offline* de coleta de dados capaz de gerar referência métrica densa sobre faces planares, sem medição manual da cena ou da plataforma.
- Implementar uma arquitetura unificada para comparar abordagens clássicas e modelos de aprendizado de máquina de fusão entre câmera RGB-D e LiDAR 2D.
- Analisar a adequação de cada método em termos de erro geométrico, cobertura, fidelidade ao laser e custo computacional na configuração específica da plataforma.

## Método

Os experimentos foram conduzidos na plataforma **HiWonder JetAuto Pro** (NVIDIA Jetson Orin Nano, câmera RGB-D Orbbec Astra Pro Plus e LiDAR 2D SLAMTEC RPLIDAR A1, sob ROS 2), com curadoria das gravações MCAP e projeção dos sensores sobre a grade RGB (640×480) considerando a distorção óptica.

{{< figure
    src="depth-vs-lidar.png"
    align="center"
    caption="Alinhamento sobre a grade RGB (`at_28s`): câmera de profundidade lacunar (esq.) e varredura esparsa do LiDAR 2D (dir.)."
>}}

Para a referência independente, dois marcadores fiduciais **ArUco** de mesmo identificador e lado conhecido são afixados em cantos opostos de uma face planar. A partir da câmera calibrada e das poses estimadas, reconstrói-se o plano compartilhado e o quadrilátero da face por interseção raio–plano, obtendo a profundidade métrica de todos os pixels da superfície.

{{< figure
    src="picture-depth-frame.png"
    align="center"
    caption="Reconstrução planar independente (`at_30s`): fotografia RGB com marcadores e quadrilátero, câmera de profundidade e plano ArUco reconstruído."
>}}

Sobre as capturas válidas, avaliaram-se 16 variantes sob três perspectivas (plano ArUco, câmera RGB-D e fidelidade ao LiDAR):

- **Métodos clássicos:** filtro guiado, suavizador global rápido (WLS), filtro bilateral conjunto, WLS com confiança e campo aleatório de Markov (MAP-MRF, com âncora suave ou rígida e fatoração de Cholesky esparsa via CHOLMOD), com e sem fusão da câmera de profundidade.
- **Modelos de aprendizado de máquina (*zero-shot*):** Depth Anything V2 com ajuste afim, KBNet (VOID-1500) e Marigold-DC.

## Resultados

Da gravação de 133,4 s (131 instantes amostrados a 1 Hz), **57 capturas** produziram faces planares válidas (média de 53 610 pixels por face e 150,1 retornos de LiDAR por quadro). O gráfico abaixo compara as 16 variantes avaliadas sobre essas 57 capturas em erro frente ao plano ArUco, fidelidade ao LiDAR 2D e tempo por quadro em computador hospedeiro.

{{< figure
    src="completion-metrics-bars.png"
    align="center"
    caption="Métricas médias de completamento sobre 57 capturas válidas: RMSE frente ao plano ArUco, fidelidade ao LiDAR 2D e tempo por quadro em computador hospedeiro."
>}}

{{< figure
    src="completion-mrf-fusion.png"
    align="center"
    caption="Comparação qualitativa: fusão global MAP-MRF com câmera RGB-D e LiDAR 2D."
>}}

{{< figure
    src="completion-marigold-dc-single.png"
    align="center"
    caption="Comparação qualitativa: Marigold-DC apenas com fotografia RGB e LiDAR 2D."
>}}

No subconjunto de 16 capturas executadas em CPU, o **Marigold-DC** foi o melhor método sem câmera (RMSE de 69,6 mm), ao custo médio de cerca de 42 min por quadro.

## Conclusão

O mecanismo de coleta com marcadores ArUco permitiu gerar capturas alinhadas e referências métricas planares de forma automatizada e independente da plataforma robótica, sem medições manuais do cenário.

Na fusão de sensores, a combinação do mapa da câmera de profundidade com a ancoragem do LiDAR 2D mostrou-se decisiva: os métodos globais (MAP-MRF e WLS com confiança) eliminaram as lacunas da câmera preservando a fidelidade geométrica e permitindo impor aderência exata ao laser, enquanto filtros rápidos em OpenCV oferecem uma alternativa de baixa latência sob maior erro. Já os métodos baseados apenas na linha do LiDAR 2D — clássicos ou treinados em outros padrões esparsos — degradam rapidamente fora do plano de varredura.

Como continuidade, destacam-se a aferição direta da referência planar com instrumento métrico externo e a medição de desempenho em tempo real diretamente na NVIDIA Jetson Orin Nano.
