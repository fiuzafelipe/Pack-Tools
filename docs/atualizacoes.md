[Pack Tools](../README.md) / Atualizações

# Atualizações automáticas

A partir da **1.0.14**, o aplicativo instalado consulta a última versão estável antes do login. Se a versão publicada for superior à instalada, o Pack Tools baixa o pacote, valida a assinatura Ed25519 do manifesto e confere o tamanho e o SHA-256 do instalador. Só então inicia a instalação silenciosa e reabre o programa.

Se a consulta falhar, você poderá seguir para a tela de login. Para repetir a verificação, feche as janelas do aplicativo e abra-o novamente. O perfil Administrador também pode usar **Configurações → Verificar atualização**.

## Arquivos de cada versão

| Arquivo | Finalidade |
| --- | --- |
| `Setup_Pack_Actions_v…exe` | Instalador para Windows. É o único arquivo necessário para a instalação manual. |
| `packtools-update.json` | Manifesto com versão, nome, tamanho e hash do instalador. |
| `packtools-update.sig` | Assinatura digital do manifesto. |

## Conferir o download da versão 1.0.14

No PowerShell, abra a pasta onde salvou o arquivo e execute o comando abaixo.

```powershell
Get-FileHash .\Setup_Pack_Actions_v1.0.14.exe -Algorithm SHA256
```

Compare o resultado com o SHA-256 da [versão 1.0.14](https://github.com/fiuzafelipe/Pack-Tools/releases/tag/v1.0.14).

```text
3fc81f074e2f81073adf9d893d7b3646cb70e8fd2d61a645c686d52e81c6f95d
```

Cada versão tem seu próprio hash. Se o valor divergir para o mesmo arquivo, interrompa a instalação e consulte o [guia de segurança](../SECURITY.md).

[Ver histórico de versões →](../CHANGELOG.md)
