# Pulso do robo Divulgai

Este repositorio existe por um motivo so: dar um relogio ao robo do Divulgai.

O servidor que hospeda o Divulgai nao executa nada sozinho por tempo. Sem alguem
chamando o endereco de pulso, o robo fica parado esperando. Enquanto o painel esta
aberto, o proprio painel manda esse pulso; quando a tela e fechada, nada acontecia.

Aqui o GitHub Actions chama o pulso a cada 5 minutos, 24 horas por dia, sem depender
de navegador, computador ligado ou painel aberto.

- Workflow: `.github/workflows/pulso.yml`
- Segredo: `PULSO_URL` (guardado nas configuracoes do repositorio, cifrado; nao aparece no codigo)
- Teste manual: aba **Actions** > **Pulso do robo Divulgai** > **Run workflow**

Texto de apoio no app: `cron-24h.md`.
