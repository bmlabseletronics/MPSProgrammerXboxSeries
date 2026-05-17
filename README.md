# MPSProgrammer

MPSProgrammer e uma ferramenta gratuita para leitura, monitoramento e programacao de controladores MPS via PMBus/I2C em placas Xbox Series S.

Este pacote publico contem somente o aplicativo pronto para uso, o firmware do RP2040/Pico e os perfis de referencia. O codigo-fonte nao faz parte deste pacote.

## Dispositivos suportados

| Controlador | Endereco PMBus 7-bit padrao | Paginas | Uso comum |
| --- | ---: | ---: | --- |
| MP2855 | `0x20` | 2 | Controlador de rail da placa Xbox Series S |
| MP2926 | `0x23` | 3 | Controlador de rail da placa Xbox Series S |

Alguns chips novos ou virgens podem responder no endereco de fabrica `0x0F`. Se o chip estiver isolado no barramento, o aplicativo consegue escanear, identificar e gravar o endereco desejado.

## Arquivos inclusos

```text
bin/
  MPSProgrammer-linux-x64-v0.1.4
  MPSProgrammer-win-x64-v0.1.4.exe
firmware/
  rp2040_mps_pmbus_lab.uf2
profiles/
  mp2855_series_s.json
  mp2926_series_s.json
checksums.sha256
```

## Hardware necessario

- Raspberry Pi Pico ou placa compativel com RP2040.
- Cabo USB com suporte a dados.
- Placa Xbox Series S ou chip MP2855/MP2926 isolado.
- GND comum entre o RP2040 e a placa alvo.

O RP2040 funciona apenas como interface USB para PMBus/I2C. Nao alimente a placa do Xbox pelo RP2040.

## Ligacao do RP2040

Use o firmware incluso neste pacote. Os pinos PMBus/I2C sao:

| Pino RP2040 | Ligar no alvo |
| --- | --- |
| `GP0` | `SDA` |
| `GP1` | `SCL` |
| `GND` | `GND` da placa |

O barramento I2C roda em 100 kHz. A comunicacao serial entre o aplicativo e o RP2040 roda em 115200 baud.

## Gravando o firmware no RP2040

1. Desconecte SDA e SCL da placa alvo.
2. Segure o botao `BOOTSEL` no Pico/RP2040.
3. Conecte o RP2040 ao USB mantendo `BOOTSEL` pressionado.
4. Um disco removivel chamado `RPI-RP2` deve aparecer.
5. Copie `firmware/rp2040_mps_pmbus_lab.uf2` para esse disco.
6. O RP2040 ira reiniciar automaticamente.
7. Ligue `GP0`, `GP1` e `GND` na placa alvo.

O proprio aplicativo tambem possui uma tela de firmware que detecta o Pico em modo BOOTSEL e grava o UF2 automaticamente.

## Executando no Windows

Execute:

```text
bin/MPSProgrammer-win-x64-v0.1.4.exe
```

Se o Windows SmartScreen avisar que o aplicativo e de fornecedor desconhecido, use a opcao avancada e escolha executar mesmo assim. Este build nao e assinado digitalmente.

## Executando no Linux

Dê permissao de execucao e rode o binario:

```bash
chmod +x bin/MPSProgrammer-linux-x64-v0.1.4
./bin/MPSProgrammer-linux-x64-v0.1.4
```

Se a porta serial nao aparecer ou nao abrir, adicione seu usuario ao grupo serial da distribuicao e entre novamente na sessao:

```bash
sudo usermod -aG dialout "$USER"
```

Na maioria das distribuicoes o RP2040 aparece como `/dev/ttyACM0` ou `/dev/ttyACM1`.

## Fluxo basico de uso

1. Grave o firmware no RP2040.
2. Ligue `GP0 -> SDA`, `GP1 -> SCL` e `GND -> GND`.
3. Prepare a placa para programacao dos MPS:
   - faca manualmente os enables necessarios: `1P1_ACTIVE_ENABLE` e enables dos grupos `A`, `B` e `C`;
   - remova os resistores `R468` e `R470` de `0 ohm` para impedir a atuacao do chipset/KIK na linha I2C durante a programacao.
4. Alimente a placa alvo com fonte de bancada ou pela alimentacao normal da placa.
5. Abra o MPSProgrammer.
6. Selecione a porta serial do RP2040.
7. Clique em conectar/escanear.
8. Confirme se o MP2855 e/ou MP2926 foram detectados nos enderecos esperados.
9. Use as telas de input, monitor, registradores e programacao conforme a necessidade.

## Perfis de programacao

Os perfis de referencia estao em `profiles/`:

- `mp2855_series_s.json`
- `mp2926_series_s.json`

O aplicativo pode carregar esses perfis para preencher a tabela de registradores e programar o chip. Ele tambem pode ler os dados do chip e salvar um novo perfil em JSON ou XLS.

A gravacao do endereco PMBus/I2C e separada da gravacao completa do perfil. Voce pode atualizar somente o endereco pela tela de input sem precisar gravar todo o profile no CI.

## Observacao sobre NVM

MP2855 e MP2926 exigem a sequencia correta de destrava e commit em NVM. O MPSProgrammer usa o fluxo validado:

- remove protecao de escrita antes da gravacao;
- escreve valores de perfil/input/registradores em RAM;
- escreve `MFR_NVM_WP` na page 1, comando `0x50`, com valor `0x8563` imediatamente antes do `STORE_USER_ALL`;
- envia `STORE_USER_ALL` (`0x15`);
- faz novo scan depois de alteracoes de endereco.

Se um endereco muda imediatamente, mas volta ao original depois de desligar e ligar a placa, a escrita nao persistiu na NVM.

## Cuidados importantes

- Use esta ferramenta somente se voce entende a placa alvo e a ligacao PMBus/I2C.
- Sempre use GND comum entre RP2040 e placa alvo.
- Nao conecte SDA/SCL antes de confirmar que o nivel logico e compativel.
- Nao use `0x00` ou `0x01` como endereco PMBus experimental.
- Teste primeiro em placas de sucata antes de programar placas de cliente.
- Mantenha a placa energizada e estavel durante escritas em NVM.

## Verificacao de integridade

No Linux, verifique os arquivos com:

```bash
sha256sum -c checksums.sha256
```

No Windows PowerShell, consulte o hash de um arquivo com:

```powershell
Get-FileHash .\bin\MPSProgrammer-win-x64-v0.1.4.exe -Algorithm SHA256
```

## Apoie o projeto

O MPSProgrammer e distribuido gratuitamente. Se a ferramenta te ajudou na bancada e voce quiser apoiar a continuidade do projeto, qualquer contribuicao via Pix e bem-vinda.

Pix: `12a88fcf-9e9c-4b69-b032-c27adc760e72`

## Contato

Para entrar em contato com o desenvolvedor, envie email para:

`bmlabseletronics@gmail.com`

## Licenca

MPSProgrammer e distribuido gratuitamente pela BM Labs. A redistribuicao dos binarios e perfis inclusos e permitida somente como parte deste pacote. O codigo-fonte e privado e nao e licenciado para redistribuicao, engenharia reversa ou revenda.
