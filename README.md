# Radar da Residência

Monitor de processos seletivos de residência médica no Brasil: inscrições abertas, provas e prazos, ordenados pela distância até a cidade do estudante, com filtros por especialidade, tipo de acesso e tipo de instituição.

## Estrutura

- `index.html` e `data.json`: versão de demonstração publicada no GitHub Pages, com dados congelados e data de expiração definida no próprio `index.html` (constante `EXPIRA`).
- `app-claude/index.html`: versão atual do app que roda como artifact no Claude. Lê os processos de uma base de dados do artifact, alimentada por uma varredura diária automática.

## Dados

Cada processo em `data.json` usa chaves curtas:

| Chave | Campo |
|---|---|
| `id` | identificador |
| `t` | título |
| `i` | instituição |
| `tp` | tipo de instituição |
| `l` | locais: `[cidade, UF, latitude, longitude]` |
| `n` | seleção nacional (1) |
| `a` | acesso: `d` direto, `p` pré-requisito |
| `e` | especialidades |
| `v` | vagas |
| `tx` | taxa |
| `ii`, `if` | início e fim das inscrições (AAAA-MM-DD) |
| `pd`, `rd` | data da prova e do resultado |
| `pt` | forma de seleção sem prova própria |
| `o` | observação |
| `lk` | link do edital ou página oficial |
| `ad` | data em que entrou na base |
| `ci` | carga inicial (não aparece como "Novo") |

Datas e valores podem mudar: o edital oficial sempre prevalece.

## Próximos passos

Migrar o app para hospedagem e banco de dados próprios, para depois publicá-lo na Google Play e na App Store.
