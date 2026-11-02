# Cédulas de votação — Convenção do Condomínio Sítio do Engenho

- `index.html` — **2ª rodada**: votação dos 41 dispositivos destacados para emenda
  na apuração de 27/04/2026. Encerrada em 11/09/2026. Cada dispositivo é exibido
  em dois blocos, o texto original e o texto em deliberação; voto contrário mantém
  o texto original.
- `referendo/index.html` — **3ª rodada**: referendo do texto consolidado dos dois
  turnos. Votação de 1º de novembro a 5 de dezembro de 2026. A cédula pede duas
  manifestações: aprovação ou rejeição do texto em bloco e, na mesma cédula, o veto
  individual de quantos dispositivos o votante entender. Veto acolhido exclui o
  dispositivo e mantém, quanto a ele, a redação da Convenção em vigor.
- `robots.txt` — bloqueia indexação por buscadores.

A cédula do referendo traz os 126 dispositivos do texto consolidado, agrupados por
título e rotulados um a um (`Art. 3º, II, b, 1`). Os 41 que tiveram a redação emendada
na 2ª rodada aparecem assinalados. Fora do período de votação a página abre em modo de
leitura, sem campos de voto.

O registro dos votos é feito por um Google Apps Script, cuja URL de implantação deve
ser preenchida na constante `SCRIPT_URL`, no topo do bloco `<script>` de cada cédula.
O código do backend não integra este repositório: fica com os demais documentos da
Convenção, nos arquivos `apps-script-2a-rodada.gs` e `apps-script-3a-rodada.gs`.
