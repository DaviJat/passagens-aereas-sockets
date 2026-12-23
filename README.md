# Venda de Passagens Aéreas com Sockets TCP/IP

**Português** | [English](README.en.md)

Sistema cliente-servidor para compra de passagens entre dez cidades brasileiras. A comunicação usa sockets TCP/IP e um protocolo próprio em JSON, sem frameworks de rede.

Projeto do Problema 1 da disciplina TEC 502 (MI - Concorrência e Conectividade), da Universidade Estadual de Feira de Santana (UEFS), desenvolvido em 2024 por Davi Jatobá Galdino e Gabriel Sena Barbosa.

## Funcionalidades

- Busca das 10 menores rotas entre duas cidades, diretas ou com conexões.
- Compra de uma rota completa, com atualização das passagens de cada trecho.
- Atendimento de vários clientes ao mesmo tempo, com uma *thread* por conexão.
- Interface gráfica em Tkinter montada a partir das respostas do servidor.
- Simulador de cliente, sem interface, para testes com vários contêineres.

## Tecnologias

Python, `socket`, `threading`, Tkinter, NetworkX, Docker e Docker Compose.

## Protocolo

Cada requisição abre uma conexão, recebe uma resposta e é encerrada. O cliente envia o método e os dados:

```json
{
  "method": "trechos_disponiveis",
  "data": { "origem": "São Paulo", "destino": "Rio de Janeiro" }
}
```

| Método | O que faz |
| --- | --- |
| `menu_principal` | Retorna a tela inicial |
| `escolher_destino` | Retorna a seleção de origem e destino |
| `trechos_disponiveis` | Lista as rotas entre as duas cidades |
| `comprar_rota` | Compra a rota escolhida |

O servidor responde com `page_layout`, a lista de botões, seleções e mensagens que o cliente deve exibir.

## Como executar

### Com Docker

Inicia o servidor e seis clientes simulados:

```bash
cd VendePass
docker compose up --build
```

### Com a interface gráfica

Requer Python 3 com Tkinter. Inicie o servidor:

```bash
pip install networkx
cd VendePass/servidor
python servidor.py
```

O terminal mostra o IP e a porta do servidor. Em outro terminal, abra o cliente e informe esses dados:

```bash
cd VendePass/cliente
python cliente.py
```

As passagens ficam salvas em `distancias.plk`. Para restaurar as quantidades iniciais, apague esse arquivo e reinicie o servidor.

## Estrutura

```text
.
├── VendePass/           # Sistema final
│   ├── cliente/         # Interface gráfica e simulador
│   └── servidor/        # Servidor, rotas e regras de compra
├── cliente-servidor/    # Protótipos de comunicação
├── Trecho/              # Protótipo de busca de rotas
└── docs/                # Relatório do projeto
```

O [relatório completo](docs/relatorio.md) descreve as decisões de projeto e os testes.
