# Gerenciador Desktop para Barbearia

[🇺🇸 English](README.md) | [🇧🇷 Português](README.pt-BR.md)

Protótipo desktop legado para registrar movimentações de uma barbearia e consultar totais. A interface foi construída com Python Tkinter e os registros são armazenados localmente em SQLite.

## Funcionalidades identificadas no código

- Registra receitas de serviços para dois barbeiros
- Registra vendas de bar, produtos e despesas
- Calcula resumos diários, mensais e anuais
- Inclui uma tela de histórico e janelas de confirmação

## Tecnologias

- Python 3
- Tkinter
- SQLite (`sqlite3`, biblioteca padrão do Python)

## Estrutura do projeto

O código da aplicação está dentro de `Barbershop-Sistem/`. A janela principal está em `barber_shop.py`; módulos auxiliares cuidam da criação do banco, inserções, histórico e diálogos.

## Executar

Execute o arquivo principal dentro da pasta `Barbershop-Sistem/`, depois de confirmar que todos os módulos Python referenciados estão presentes:

```bash
python barber_shop.py
```

## Status e observação sobre dados

Este é um protótipo antigo e não foi verificado como pronto para produção. Ele cria um banco SQLite local chamado `buy.db`. Não envie dados reais de clientes, funcionários ou finanças para o repositório.

## Licença

O repositório ainda não documenta uma licença específica.
