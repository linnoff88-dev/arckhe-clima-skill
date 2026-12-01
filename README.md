[![arckhe-clima-skill — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-clima-skill/guia/index.html)

# 🌦️ Clima

Skill do Claude para consultar e interpretar clima atual, previsão horária e diária,
qualidade do ar, índice UV, pólen, condições marítimas, vazão de rios e histórico
meteorológico pela API **Open-Meteo** — sem chave de API.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-clima-skill/guia/**

## Instalação

```bash
git clone https://github.com/linnoff88-dev/arckhe-clima-skill ~/.claude/skills/clima
```

## Uso rápido

```bash
python3 scripts/clima.py geocode  --location "São Paulo, SP"
python3 scripts/clima.py forecast --location "São Paulo, SP" --days 7
python3 scripts/clima.py air      --location "Brasília, DF" --days 5 --hourly
python3 scripts/clima.py marine   --location "Ubatuba, SP" --days 5
python3 scripts/clima.py flood    --location "Blumenau, SC" --days 14
python3 scripts/clima.py history  --location "Porto Alegre, RS" --start 2025-01-01 --end 2025-01-31
```

Veja `SKILL.md` para o fluxo completo e `references/` para interpretação
(códigos WMO, faixas de AQI, níveis UV) e detalhes das APIs.

Dados por [Open-Meteo](https://open-meteo.com).
