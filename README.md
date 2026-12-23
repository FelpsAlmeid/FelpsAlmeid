<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-escuro.svg">
  <img src="assets/banner-claro.svg" alt="Felipe de Almeida. Infraestrutura, redes e automação." width="100%">
</picture>

Oi, eu sou o Felipe, de Quixeramobim, no Ceará. Monto e mantenho infraestrutura: servidores, monitoramento de rede e as integrações que fazem os sistemas conversarem entre si.

## Em destaque: [homelab-infra](https://github.com/FelpsAlmeid/homelab-infra)

A infraestrutura que mantenho em Proxmox, com configurações de referência, scripts e o motivo de cada decisão.

- [**Inventário que vira monitoramento**](https://github.com/FelpsAlmeid/homelab-infra/tree/main/servicos/netbox-zabbix-sync): o que é marcado no NetBox entra sozinho no Zabbix, e os alertas abrem chamados no GLPI.
- [**Alerta de queda de fibra**](https://github.com/FelpsAlmeid/homelab-infra/tree/main/servicos/n8n/verificacao-ctos): a cada 5 minutos, o n8n cruza os clientes que caíram e avisa no Discord qual caixa foi afetada.
- [**Painéis de atendimento**](https://github.com/FelpsAlmeid/homelab-infra/tree/main/servicos/grafana): dados de atendimento reunidos no Postgres e mostrados no Grafana.
- [**Pedidos de música por QR Code**](https://github.com/FelpsAlmeid/homelab-infra/tree/main/servicos/pedidos): serviço em Python que recebe pedidos do público e atualiza a transmissão em tempo real.
- [**Lições aprendidas**](https://github.com/FelpsAlmeid/homelab-infra/blob/main/docs/licoes-aprendidas.md): problemas reais da montagem, com a causa e a solução.

## Outros projetos

- [**Duna**](https://duna.felps.fun): servidor de retake de CS2 no Ceará, com plugin próprio em C# e um site que mostra o mapa e quantas pessoas estão jogando.
- **Poker QXB**: mesa de poker ao vivo entre amigos. O crupiê opera pelo celular, e a TV, a transmissão no OBS e o celular de cada jogador mudam no mesmo instante. Feito em Node.js, com WebSocket.

## O que eu uso

| Área | Ferramentas |
|---|---|
| Servidores | Proxmox VE, Debian, LXC, Docker |
| Redes | MikroTik, WireGuard, Nginx Proxy Manager |
| Monitoramento | Zabbix, NetBox, GLPI, Grafana |
| Automação e dados | n8n, PostgreSQL |
| Código | Python, JavaScript (Node.js), C#, Shell |

## Contato

[LinkedIn](https://www.linkedin.com/in/felpsalmeid/)
