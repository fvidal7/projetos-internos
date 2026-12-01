# UpFlow

Envio das filmagens das câmeras usadas pelos colaboradores em campo: dos HDs externos das bases para os Drives compartilhados do Google, com um painel local para o setor de apoio.

**Stack:** Python 3.12 · rclone · MongoDB Atlas · painel local em HTML/JS servido pelo próprio Python · launcher em C#

## O problema

São de 250 a 300 câmeras espalhadas pelas bases. Só a base piloto, com cerca de 40 câmeras, gera uns 700 GB de vídeo por semana. Subir isso à mão, pasta por pasta, não tinha como dar certo toda semana. Quando a internet caía, a cota do Google acabava ou alguém desconectava o HD, não dava para saber o que tinha subido e o que não tinha.

## O que eu fiz

- **Script de envio** que sobe direto do HD para o Drive (as estações não têm espaço para copiar antes), em até 4 tentativas com espera crescente. Se o HD é desconectado, ele espera voltar em vez de gastar tentativa.
- **Conferência no final:** cada envio termina com uma comparação por checksum entre a origem e o Drive. Envio com conferência falhando nunca aparece como "tudo enviado".
- **Painel para o apoio,** acessível só na própria máquina: detecta o HD sozinho, mostra o progresso por colaborador, permite parar o envio e lista as pendências. Se um envio falha, ele tenta de novo a cada 30 minutos.
- **Registro de cada execução e de cada arquivo no MongoDB Atlas,** com uma fila local quando o banco está fora do ar.
- **Manual de instalação em PDF,** gerado por script, para montar uma estação nova sem depender de mim.

## Decisões que valeram a pena

- **Cota do Google:** cada conta envia até 750 GB por dia. Quando a cota acaba, o script percebe pelo log e passa para uma conta reserva no mesmo Drive.
- **O sistema nunca cria nem renomeia pastas no Drive.** O nome da pasta no Windows define o nome no Drive, então não existe pasta "fantasma" criada por engano.
- **Arquivo deixado de fora precisa aparecer.** Numa estação, arquivos fora do padrão de pastas eram pulados em silêncio e o painel ficava verde. Agora cada arquivo que não entra no envio aparece com o motivo (fora da pasta da semana, nome com espaço, ainda sendo copiado) e o que fazer.
- **Estação falsa para testes,** que simula o HD e o Drive. Dá para testar o painel sem Windows e sem enviar nada.
