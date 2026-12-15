# OpenAC.Net.NFSe.Web

Integra a NFS-e municipal a aplicações ASP.NET Core em .NET 8, 9, 10 e 11. Cada requisição recebe um `IOpenNFSeClient` com configuração e coleção de notas próprias.

## Instalação

```shell
dotnet add package OpenAC.Net.NFSe.Web
```

## Consultar uma NFS-e em uma Minimal API

Em um projeto criado com `dotnet new web`, use o seguinte `Program.cs`. Configure a seção `NFSe` no host com o código IBGE, o CNPJ, a inscrição municipal, o caminho do PFX e a senha. Variáveis de ambiente como `NFSe__Certificado` e `NFSe__SenhaCertificado` também são aceitas pelo ASP.NET Core.

```csharp
using OpenAC.Net.DFe.Core.Common;
using OpenAC.Net.NFSe;

var builder = WebApplication.CreateBuilder(args);
var empresa = builder.Configuration.GetRequiredSection("NFSe");
builder.Services.AddOpenNFSeWeb(config =>
{
    config.WebServices.CodigoMunicipio = empresa.GetValue<int>("Municipio");
    config.WebServices.Ambiente = DFeTipoAmbiente.Homologacao;
    config.PrestadorPadrao.CpfCnpj = empresa["CpfCnpj"]!;
    config.PrestadorPadrao.InscricaoMunicipal = empresa["InscricaoMunicipal"]!;
    config.Certificados.Certificado = empresa["Certificado"]!;
    config.Certificados.Senha = empresa["SenhaCertificado"]!;
    config.WebServices.Usuario = empresa["Usuario"] ?? "";
    config.WebServices.Senha = empresa["Senha"] ?? "";
    config.Arquivos.PathSchemas = Path.Combine(AppContext.BaseDirectory, "Schemas");
}, options =>
{
    options.TimeoutOperacao = TimeSpan.FromSeconds(100);
    options.TimeoutTentativa = TimeSpan.FromSeconds(30);
    options.TimeoutsPorOperacao[nameof(IOpenNFSeClient.EnviarAsync)] = TimeSpan.FromMinutes(2);
    options.PersistenciaHabilitada = false;
});

var app = builder.Build();
app.MapGet("/nfse/{numero:int}", async (int numero, IOpenNFSeClient client, CancellationToken ct) =>
{
    var retorno = await client.ConsultaNFSeAsync(numero, cancellationToken: ct);
    return Results.Ok(new
    {
        retorno.Sucesso,
        Numeros = retorno.Notas.Select(nota => nota.IdentificacaoNFSe.Numero),
        Erros = retorno.Erros.Select(erro => new { erro.Codigo, erro.Descricao })
    });
});
app.Run();
```

Execute a aplicação e consulte `GET /nfse/123`, trocando `123` pelo número da nota no município configurado. O campo `Sucesso` informa o resultado fiscal da consulta. O cliente aceita o certificado pelo caminho do arquivo ou por `CertificadoBytes` e verifica a chave privada e o período de validade.

## Multiempresa

Implemente `INFSeConfigurationProvider<ConfigNFSe>` e `INFSeCertificateProvider` e registre:

```csharp
services.AddOpenNFSeWebMultiTenant<EmpresaConfigurationProvider, EmpresaCertificateProvider>();

using var client = await factory.CreateAsync(empresaId, cancellationToken);
var result = await client.ConsultaNFSeAsync(numero, cancellationToken: cancellationToken);
```

`factory` implementa `IOpenNFSeClientFactory`. Cada chamada deve receber uma configuração nova, exclusiva para aquele cliente. Os providers são singletons e precisam ser seguros para concorrência. Resolva `empresaId` a partir do contexto autenticado da aplicação consumidora.

Os handlers HTTP são separados por empresa, certificado, endpoint, TLS, proxy e regras de comunicação. Credenciais e cabeçalhos de autenticação são aplicados por requisição. Cookies não são compartilhados. O pool do `DFeHttpTransport` gerencia a renovação de handlers e conexões.

## Comunicação e limites

As operações municipais existentes continuam disponíveis na API síncrona de `OpenNFSe`. Os métodos `Async` executam esses provedores em uma thread de trabalho e propagam o cancelamento até o HTTP; eles ainda ocupam uma thread durante a comunicação síncrona do provedor. Operações assíncronas são serializadas por cliente. Use clientes independentes para concorrência e não altere sua configuração ou suas notas durante uma operação.

Timeouts de operação, de tentativa e do provedor são limites cumulativos: prevalece o primeiro a expirar. O timeout próprio do provedor é configurado por `AjustaAguardaConsultaRet` e `AguardarConsultaRet`, em segundos.

Tentativas seguem `WebServices.Tentativas` e `IntervaloTentativas`. Repetição automática é permitida somente para métodos HTTP seguros. POSTs, inclusive consultas SOAP, emissão, cancelamento e substituição, não são repetidos automaticamente. Respostas fiscais continuam em `RetornoWebservice`; falhas de transporte são expostas como `NFSeTechnicalException`. Cancelamento mantém `OperationCanceledException`.

Logs, `ActivitySource` e métricas usam o nome `OpenAC.Net.NFSe.Web`. Métricas: `openac.nfse.operations` e `openac.nfse.operation.duration`. Os logs próprios não incluem XMLs, senhas ou cabeçalhos de autenticação. Configure separadamente o logging HTTP do host se os endpoints de um provedor incluírem dados sensíveis em URLs.

## Documentos

A persistência Web é desabilitada por padrão, mesmo quando as flags legadas de salvamento estão habilitadas. Para ativar, configure `PersistenciaHabilitada`, `CaminhoDocumentos` e as flags correspondentes de `Geral`, `WebServices` e `Arquivos`.

`FileSystemNFSeDocumentStore` usa a raiz do host, separa diretórios por hash da empresa, categoria e mês e evita sobrescritas por colisão de nome. Pode ser substituído por uma implementação de `IDFeDocumentStore`, por exemplo para armazenamento de objetos. O transporte também pode ser substituído por `IDFeHttpTransport`; registre suas implementações antes de `AddOpenNFSeWeb`.

O catálogo de municípios continua sendo compartilhado pelo processo. Carregue e configure o catálogo na inicialização do host; não o modifique durante requisições concorrentes.

Veja também [o exemplo ASP.NET Core](https://github.com/OpenAC-Net/OpenAC.Net.NFSe/tree/main/src/OpenAC.Net.NFSe.Web.Exemplo) e [o DANFSe Web](https://www.nuget.org/packages/OpenAC.Net.NFSe.DANFSe.PDFSharp.Web/).


## Infraestrutura compartilhada

A partir do DFe.Core 1.8.0, os clientes herdam `DFeHttpServiceClient`.
O envio desktop e os adaptadores web usam `DFeHttpTransportBase`, com leitura do corpo
incluída no timeout. `DFeHttpResponse` centraliza BOM, UTF-8 válido e fallback de charset.
A política Polly do host continua sendo a única camada de retentativas no web.
O desktop mantém um único envio por operação, cookies desabilitados e nenhuma
descompactação automática; a subclasse desktop apenas seleciona essa política do Core.

`ConfigNFSe` herda os contratos `HttpTransport`, `DocumentStore` e `OperationToken` do Core.
`NFSeDocument` implementa `IDFeDocument`, mantendo os metadados usados pelo host para
isolar empresas. `NFSeCategorias` preserva os nomes anteriores das pastas web:
`Rps`, `NFSe`, `SolicitacaoSoap`, `RespostaSoap`, `SolicitacaoTecnica` e `RespostaTecnica`.
No desktop, RPS, NFSe, SOAP e mensagens técnicas continuam usando os métodos de caminho
originais. A gravação e o tratamento de colisões são delegados ao DFe.Core.

Provedores municipais continuam com suas APIs síncronas e adaptações assíncronas existentes;
a unificação do transporte não converte automaticamente cada implementação fiscal em async.
