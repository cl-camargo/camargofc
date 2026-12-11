# Camargo Futebol Clube

Portal oficial do Camargo Futebol Clube, de Paraíso do Tocantins (TO), dedicado à comunicação institucional e à preservação da memória esportiva.

**Site oficial:** https://camargofc.com.br

## Funcionalidades
- Notícias, agenda de jogos e próximos confrontos.
- Elencos, conquistas e acervo histórico.
- Interface adaptada a computadores e dispositivos móveis.
- Atualização de referências de cache por hash.

## Tecnologias
HTML, CSS, JavaScript, Python (script de manutenção), Git e GitHub. Publicação web com domínio próprio.

## Execução local
Clone o repositório e execute `python3 -m http.server 8000` na raiz. Acesse http://localhost:8000.

## Manutenção
Consulte AGENTS.md, CLAUDE.md e CHANGELOG.md.

## Cache
Execute `python3 scripts/atualizar-cache.py` para atualizar referências por hash; `--check` verifica sem gravar. O workflow de commits automáticos permanece desativado.

## Agenda e Home
A Home lê agenda.html. Cada confronto deve ter data-inicio ISO 8601 com fuso -03:00 e estado explícito (ver AGENTS.md). Jogos encerrados, adiados ou cancelados não aparecem como próximos. Horário passado não significa partida encerrada.

## Portfólio
Projeto mantido por [Carlos Leandro Camargo](https://github.com/cl-camargo).
