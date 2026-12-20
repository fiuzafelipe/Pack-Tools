<div align="center">

# Pack Tools

**Ferramentas de suporte técnico para Windows**  
Fiuza Technology

[![Baixar instalador para Windows](https://img.shields.io/badge/Baixar_instalador-Windows-0969DA?style=for-the-badge)](https://github.com/fiuzafelipe/Pack-Tools/releases/latest)
[![Versão estável](https://img.shields.io/github/v/release/fiuzafelipe/Pack-Tools?label=vers%C3%A3o&style=for-the-badge&color=16794b)](https://github.com/fiuzafelipe/Pack-Tools/releases/latest)

[Última versão](https://github.com/fiuzafelipe/Pack-Tools/releases/latest) · [Histórico de versões](https://github.com/fiuzafelipe/Pack-Tools/releases)

</div>

O Pack Tools reúne em um só aplicativo as ferramentas usadas para diagnosticar redes, consultar logs e dar suporte a ambientes de venda.

| Área | Recursos |
| --- | --- |
| **Conectividade** | Diagnóstico de rede e acesso SSH |
| **Frente de caixa** | TEF, Pinpad e Econect |
| **Dados e sistema** | MySQL, painel XML, logs e certificados digitais |

## Instalação

1. Abra a [última versão estável](https://github.com/fiuzafelipe/Pack-Tools/releases/latest) e, em **Assets**, baixe o arquivo `Setup_Pack_Actions_v…exe`.
2. Execute o instalador com permissão de administrador e mantenha a pasta padrão.
3. Abra **Actions** pelo menu Iniciar e entre com sua conta.

> [!TIP]
> **Já usa a versão 1.0.13 ou anterior?** Instale a versão atual manualmente uma vez para ativar as próximas atualizações automáticas.

## Atualizações automáticas

A partir da versão **1.0.14**, o aplicativo procura uma versão estável mais recente antes do login. Quando encontra uma, verifica a assinatura do manifesto e a integridade do instalador, instala a atualização e reabre o programa.

Se a consulta falhar, a tela de login continua disponível. Os arquivos `packtools-update.json` e `packtools-update.sig` são usados pelo aplicativo. Para a instalação manual, basta baixar o **.exe**.

<details>
<summary>Por que o Windows pode exibir “Fornecedor desconhecido”?</summary>

Na versão 1.0.14, a assinatura Ed25519 protege o manifesto usado pelo atualizador. O instalador não possui assinatura Authenticode do Windows. Baixe o arquivo somente pela [página oficial de versões](https://github.com/fiuzafelipe/Pack-Tools/releases).

</details>
