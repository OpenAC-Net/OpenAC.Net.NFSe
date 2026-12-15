# OpenAC.Net.NFSe.DANFSe.PDFSharp.Web

Gera o DANFSe em memória e devolve o PDF como resposta HTTP em aplicações ASP.NET Core (.NET 8, 9, 10 e 11). O serviço recebe uma nota autorizada ou uma coleção de notas para reunir no mesmo documento.

## Instalação

```shell
dotnet add package OpenAC.Net.NFSe.DANFSe.PDFSharp.Web
```

## Baixar o DANFSe em uma Minimal API

O exemplo recebe o XML de uma NFS-e autorizada no corpo da requisição. Em um projeto criado com `dotnet new web`, coloque o código abaixo em `Program.cs` e ajuste o código IBGE ao município que emitiu o XML.

```csharp
using System.Xml;
using System.Xml.Linq;
using OpenAC.Net.NFSe;
using OpenAC.Net.NFSe.DANFSe.PDFSharp.Web.Service;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddOpenDANFSeWeb(options =>
{
    options.ForcarDownload = true;
    options.NomeArquivo = nota => $"DANFSe-{nota.IdentificacaoNFSe.Numero}.pdf";
});

var app = builder.Build();
app.MapPost("/danfse", async (HttpRequest request, IOpenDANFSeWeb pdf, CancellationToken ct) =>
{
    XDocument xml;
    try
    {
        xml = await XDocument.LoadAsync(request.Body, LoadOptions.None, ct);
    }
    catch (XmlException)
    {
        return Results.BadRequest("Informe um documento XML válido.");
    }

    using var nfse = new OpenNFSe();
    nfse.Configuracoes.WebServices.CodigoMunicipio = 3529005; // Marília (SP)
    var nota = nfse.NotasServico.Load(xml);
    return await pdf.GerarResultadoAsync(nota, cancellationToken: ct);
});
app.Run();
```

Inicie a aplicação com `dotnet run --urls http://localhost:5080`. Com um arquivo `nfse.xml` do município configurado, faça o download do documento.

```shell
curl --fail --header "Content-Type: application/xml" --data-binary @nfse.xml http://localhost:5080/danfse --output danfse.pdf
```

## Conteúdo, layout e impressão por empresa

`GerarResultadoAsync` cria a resposta HTTP com o tipo `application/pdf`. Ative `ForcarDownload` para sugerir o download ao navegador. Para armazenar o PDF ou anexá-lo a uma mensagem, chame `GerarAsync` e use os bytes de `Conteudo` no documento retornado. O serviço também aceita um array de notas para gerar um único PDF.

No registro de `AddOpenDANFSeWeb`, ajuste `options.Configuracoes` para definir cabeçalho, margens e logotipos. Para personalizar por empresa, implemente `INFSeConfigurationProvider<DANFSeWebOptions>`, retorne opções novas em cada chamada e registre `AddOpenDANFSeWeb<EmpresaDANFSeConfigurationProvider>()`. Passe a identidade da empresa em `GerarAsync` ou `GerarResultadoAsync`. O token permite cancelar a obtenção da configuração. A renderização pelo PDFsharp é síncrona.
