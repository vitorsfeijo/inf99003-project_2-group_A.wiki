# 08/11/2026

- Implementação do feedback dos stakeholders:
  - âncora e prazo rígido;
  - categorias profissionais, incluindo ACS;
  - vínculo com equipe, inclusão fora do contorno e transferência entre unidades;
  - áreas de risco;
  - folga entre visitas e margem nos prazos;
  - editores de equipes e de pacientes, e cadastro de paciente no mapa.
- Roteador de caminhada próprio, sem Docker. Comparado ao OSRM em 930 pares de pontos, a diferença mediana foi de 1,0% no tempo e 0,1% na distância. O app passou a abrir com Iniciar-Aplicativo.bat ou npm run app.
- Achado: o mapa da BBBike usado nos experimentos não cobre a Restinga, o extremo sul nem as ilhas. As distâncias da Restinga nos experimentos não representam o bairro (34 de 210 pares de pacientes a menos de 50 m). O mapa novo da Geofabrik cobre 129 de 132 territórios.

# 09/11/2026

- Estado anterior guardado na branch Ciclo-2.
- 6 commits na main (núcleo, servidor, roteador, interface, app, documentação) e push.

# 10/11/2026

- Nova funcionalidade: número de profissionais por visita (padrão 1, por exemplo 2 para um acamado) e quantidade por categoria em cada equipe.
- Verificação:
  - 18 de 18 testes passam;
  - teste ponta a ponta pela API e pelo navegador;
  - regressão dos três estudos sem diferenças nas 5.103 linhas de resultados.
  - Commit e push.
- Criação dos slides do checkpoint com as mudanças desde o pitch.

# 11/11/2026

- Slides adaptados à orientação do professor: tabelas "modificação / justificativa", separação entre alterações realizadas e previstas, e a origem de cada uma (feedback dos stakeholders de 06/11, grupo ou achado técnico).

# 12/11/2026

- Capturas de tela do app rodando incluídas nos slides: um slide novo com o estado atual do artefato, e telas nos slides de equipes, território e folga.