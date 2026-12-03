# Remote Control: trabajar con los proyectos desde el móvil

Remote Control deja manejar desde la app de Claude del móvil, o desde
claude.ai/code, sesiones de Claude Code que corren en el Mac. Todo se ejecuta
en el Mac (archivos, git, `xcodebuild`, `devicectl`); el móvil solo muestra la
conversación y manda mensajes y aprobaciones.

## Alcance

- Una sesión está atada a **una carpeta**. No hay un panel único con todos los
  proyectos: cada proyecto necesita su propia sesión o su propio servidor.
- El Mac tiene que estar **encendido y despierto**. Si se duerme, se corta.
- Para desplegar en el iPhone y el Watch, los dos tienen que estar cerca del
  Mac, igual que sentado delante.
- Los permisos que no estén concedidos se aprueban desde el móvil.

## Opción 1: una sesión por proyecto

1. En la carpeta del proyecto: `claude`.
2. Dentro de la sesión: `/remote-control` (alias `/rc`). Da un enlace y un QR.
3. En el móvil: app de Claude, sección de sesiones de Claude Code. Salen todas
   las sesiones activas y se cambia entre ellas.

Lo más simple, pero cada sesión tiene que seguir abierta en un terminal.

## Opción 2: modo servidor (`claude remote-control`)

Sin sesión abierta: el servidor queda a la espera y las sesiones se arrancan
desde el móvil.

```bash
cd ~/Documents/Antigravity/<proyecto>
claude remote-control --name <proyecto>
```

Opciones útiles (comprobadas con `claude remote-control --help`, Claude Code
2.1.332):

- `--name <nombre>`: nombre que se ve en claude.ai/code.
- `--spawn <same-dir|worktree|session>`: dónde arrancan las sesiones nuevas
  (por defecto `same-dir`; `worktree` aísla cada una en su worktree).
- `--permission-mode <modo>`: modo de permisos de las sesiones nuevas.
- `-c` / `--continue`: reengancha la última sesión de esta carpeta, si es de
  hace menos de unas 4 horas.

Sigue siendo **una carpeta por servidor**: para varios proyectos, varios
servidores.

## Varios proyectos siempre listos

Un `tmux` con un servidor por proyecto, y el Mac sin dormirse mientras está
enchufado:

```bash
caffeinate -s &   # evita la suspensión mientras hay corriente
tmux new-session -d -s rc-gym  -c ~/Documents/Antigravity/Gym-tracker 'claude remote-control --name gym-tracker'
tmux new-session -d -s rc-otro -c ~/Documents/Antigravity/<otro>      'claude remote-control --name <otro>'
```

Ver o parar: `tmux ls`, `tmux attach -t rc-gym`, `tmux kill-session -t rc-gym`.
Para que arranquen solos con el Mac haría falta un `launchd`; no está montado.

## Ver la app en marcha

Remote Control enseña la conversación y el código, no la app. Para verla en el
móvil: `npm run dev` y abrir `http://<ip del Mac>:5173` con los dos en la misma
red. Recuerda que sin `.env.local` la página sale en blanco (ver CLAUDE.md).
