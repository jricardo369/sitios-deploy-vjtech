# sitios-deploy-vjtech
Sitios deploy en server vjtech.

Servicios servidos por un reverse proxy nginx en el **puerto 80** (el API se despliega en su propio compose):

| Ruta | Servicio | Repo |
|---|---|---|
| `/thunder-team/` | `thunder` | sitio-team-thunder |
| `/vj-tech/` | `vjtech` | landing-page-vjtech |
| `/app-gastos/` | `gastos` | app-gastos-web (SPA Ionic/Angular) |
| `/seg-gastos/` | API en el host `:8080` | app-gastos-api (deploy propio) |

## Setup one-time en el EC2

```bash
sudo systemctl enable --now docker
sudo apt install -y docker-compose-plugin   # si no esta
sudo ss -ltnp | grep ':80 '                 # debe estar libre
mkdir -p ~/sitios
git clone --branch master https://github.com/jricardo369/sitios-deploy-vjtech.git ~/sitios/sitios-deploy-vjtech
cd ~/sitios/sitios-deploy-vjtech
bash deploy.sh
```

Security Group: abrir inbound **TCP 80** desde `0.0.0.0/0`. El 8080 del API no necesita estar abierto.

## Deploys

Automaticos por GitHub Actions (push a `master` en cualquiera de los tres
repos de sitios). El API `/seg-gastos/` se despliega con el workflow de
`app-gastos-api` y se publica aqui. Manual: `cd ~/sitios/sitios-deploy-vjtech && bash deploy.sh`.

Secrets requeridos en cada repo de sitio: `EC2_HOST`, `EC2_USER`,
`EC2_SSH_KEY`, `EC2_PATH` (= `sitios/sitios-deploy-vjtech` o ruta absoluta).
