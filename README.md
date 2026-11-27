# Barbeiro à Vista!

Prova de conceito de ciência cidadã para registro fotográfico e georreferenciado de possíveis barbeiros, destinada à avaliação de viabilidade por pesquisadores.

## Funcionalidades
- Captura de imagem pelo celular e pré-visualização.
- Geolocalização mediante permissão, com precisão estimada.
- Horário do dispositivo e contato opcional.
- Dados fictícios e simulação de envio.

## Privacidade e escopo
Não há backend, envio, analytics ou armazenamento persistente implementado. O tratamento ocorre na página; o provedor de hospedagem pode processar dados técnicos de acesso. Não é um canal oficial de vigilância. A coleta real depende da definição institucional, ética e legal do piloto.

## Execução
Sirva index.html via HTTPS ou localhost. Para publicar, acesse Settings > Pages > Deploy from a branch, selecione main e / (root).

## Arquitetura futura
GitHub Pages → Google Apps Script → Google Drive e Google Sheets com acesso restrito. A integração e suas limitações ainda precisam ser validadas.

## Licença
MIT, exclusivamente para código e documentação; não abrange dados pessoais, fotografias ou registros científicos futuros.
