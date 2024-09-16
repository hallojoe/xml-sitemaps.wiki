Setup a single file XML sitemap.

Create a class that implement the generic interface `IXmlSiteMap`. Then pass the `XmlSiteMap` as generic argument like so: `IXmlSiteMap<XmlSiteMap>`. To satisfy the interface you must implement property `FileName` and method `GetXmlSiteMap(HttpContext httpContext)`   

`FileName` is the path you want the sitemap XML output to be served from. If you provide `sitemap.xml` then the sitemap will be served from: `https://domain.extension/sitemap.xml`. Note that any call to `sitemap.xml` in a multihost scenario, you 

```cs
public class XmlSiteMapService : IXmlSiteMap<XmlSiteMap>
{
    public string FileName => "sitemap.xml";

    public XmlSiteMap GetXmlSiteMap(HttpContext httpContext)
    {
        var xmlSiteMap = new XmlSiteMap();
        
        xmlSiteMap.Urls.Add(new XmlSiteMapUrl()
        {
            Location = "https://...",
            LastModified = DateTime.UtcNow,
            ChangeFrequency = ChangeFrequency.Daily,
            Priority = .5
        });

        ...

        return xmlSiteMap;
    }
}

```