# OpenAC.Net.NFSe

Biblioteca .NET para emissão, consulta, substituição e cancelamento de notas fiscais de serviço eletrônicas (NFS-e). O componente `OpenNFSe` usa o código IBGE do município para selecionar o provedor. As operações disponíveis dependem do serviço oferecido pela prefeitura.

## Instalação

```shell
dotnet add package OpenAC.Net.NFSe
```

## Municípios e operações

O catálogo associa cada município ao provedor e à versão do leiaute. Há implementações para padrões como ABRASF 1.x e 2.x e para provedores como Ginfes, Betha, ISSNet, SigISS e WebISS. Consulte a entrada do código IBGE da prefeitura para identificar a integração usada. [Catálogo de municípios](https://github.com/OpenAC-Net/OpenAC.Net.NFSe/blob/main/src/OpenAC.Net.NFSe/Resources/Municipios.nfse).

Conforme o provedor, é possível transmitir RPS individualmente ou em lote, consultar o processamento pelo protocolo, localizar a NFS-e pelo RPS e solicitar cancelamento ou substituição. O envio síncrono e o envio com consulta posterior dependem das operações oferecidas pela prefeitura.

## Enviar um RPS e consultar o lote em homologação

O exemplo usa um arquivo `rps.xml` preenchido no leiaute do município e pressupõe que o provedor aceite envio assíncrono e consulta de lote. Informe o código IBGE, os dados do prestador e o caminho do certificado PFX nas variáveis de ambiente abaixo. Disponibilize os esquemas XML do pacote no diretório `Schemas` da aplicação. Se o provedor exigir credenciais de acesso, configure também `WebServices.Usuario` e `WebServices.Senha`.

```csharp
using System;
using System.IO;
using OpenAC.Net.DFe.Core.Common;
using OpenAC.Net.NFSe;

using var nfse = new OpenNFSe();
var config = nfse.Configuracoes;
config.WebServices.CodigoMunicipio = int.Parse(Ler("NFSE_MUNICIPIO"));
config.WebServices.Ambiente = DFeTipoAmbiente.Homologacao;
config.PrestadorPadrao.CpfCnpj = Ler("NFSE_CNPJ");
config.PrestadorPadrao.InscricaoMunicipal = Ler("NFSE_INSCRICAO");
config.Certificados.Certificado = Ler("NFSE_PFX");
config.Certificados.Senha = Ler("NFSE_SENHA_PFX");
config.Arquivos.PathSchemas = Path.Combine(AppContext.BaseDirectory, "Schemas");

using var xml = File.OpenRead("rps.xml");
nfse.NotasServico.Load(xml);
var lote = int.Parse(Ler("NFSE_LOTE"));
var envio = nfse.Enviar(lote);
if (!envio.Sucesso || string.IsNullOrWhiteSpace(envio.Protocolo))
{
    foreach (var erro in envio.Erros)
        Console.Error.WriteLine($"{erro.Codigo} - {erro.Descricao}");
    return;
}

Console.WriteLine($"Lote {lote}, protocolo {envio.Protocolo}");
var consulta = nfse.ConsultarLoteRps(lote, envio.Protocolo);
foreach (var erro in consulta.Erros)
    Console.Error.WriteLine($"{erro.Codigo} - {erro.Descricao}");
Console.WriteLine($"Situação do lote: {consulta.Situacao}");
foreach (var nota in consulta.Notas)
    Console.WriteLine($"NFS-e {nota.IdentificacaoNFSe.Numero}");

static string Ler(string nome) => Environment.GetEnvironmentVariable(nome)
    ?? throw new InvalidOperationException($"Informe {nome}.");
```

O protocolo identifica o lote recebido. Guarde-o junto ao número do lote. Se a primeira consulta indicar processamento pendente, use esses mesmos dados para consultar novamente no intervalo indicado pelo provedor.

A aplicação de demonstração também exemplifica o preenchimento de notas e a seleção de municípios. [Demonstração em Avalonia](https://github.com/OpenAC-Net/OpenAC.Net.NFSe/tree/main/src/OpenAC.Net.NFSe.Demo).
