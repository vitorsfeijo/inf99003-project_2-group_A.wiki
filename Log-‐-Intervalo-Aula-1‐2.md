# 25/10/2026

- Estudo do projeto herdado (PHVD-APS) e resumo geral.
- Reexecução dos três experimentos com o OSRM: fatorial, cidade inteira e 250 pacientes. O fatorial e o de 250 bateram linha a linha com os resultados versionados. O da cidade inteira variou na segunda casa decimal (+6,42 contra +6,45 p.p.) por causa de um mapa mais novo.
- Duas correções no fluxo dos experimentos:
start-walking-osrm.sh passou a usar --keepalive-timeout 3600, porque o OSRM fechava conexões e os lotes longos falhavam.
- Ficou registrado que long-horizon reaproveita os JSONs versionados e que eles precisam ser apagados para reexecutar de fato.
- Pitch para os stakeholders da saúde.
- Configuração do artefato no computador (OSRM, mapa .pbf).


# 06/11/2026

- Revisão dos dados usados no protótipo (o que é real e o que é sintético) e do arquivo GPX exportado.
- Preparação da apresentação do pitch, com foco nos slides dos experimentos (10 a 13).
