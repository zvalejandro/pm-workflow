# PM-workflow

Claude Code plugin to generate Product Requirements Documents (PRDs)

## Instalacion

### Para el equipo (repo publicado en GitHub)

Cada persona del equipo corre esto una sola vez en su maquina:

Agregar el marketplace
```bash
claude plugin marketplace add zvalejandro/pm-workflow
```

Instalar el plugin
```bash
claude plugin install pm@pm-workflow
```

Los comandos `/pm:start`, `/pm:prd`, etc quedan disponibles despues de instalar.

### Actualizar cuando hay cambios nuevos

Cuando alguien hace push de cambios al repo, cada persona necesita refrescar su copia local:
```bash
claude plugin marketplace update pm-workflow
claude plugin update pm@pm-workflow
```

Si `claude plugin update` no existe en tu version de Claude Code, como alternativa:
```bash
claude plugin uninstall pm@pm-workflow
claude plugin install pm@pm-workflow
```

### Desarrollo local (antes de hacer push)

Para probar cambios sin publicarlos todavia, apunta el marketplace a tu carpeta local:
```bash
claude plugin marketplace add /../pm-workflow
claude plugin install pm@pm-workflow
```

Flujo de trabajo: edita los archivos en el repo clonado (`commands/`, `resources/`), nunca en `~/.claude/plugins` directamente (esa carpeta es la copia instalada, no la fuente). Cuando quede bien, haz commit y push a GitHub, y avisa al equipo para que corran el update.

## Commands


## Author

Alex Zaraos ([@zvalejandro](https://github.com/zvalejandro))

## License

MIT
