Bridging between a software's internal object model and other data formats (XML, relational DBs, JSON, etc...) is an endeavor riddled with challenges, and very rarely a perfect, uncompromising solution survives the impact with the real world; for this reason **MapXML** is not meant to handle all kinds of XML structure, and it focuses instead on structures that already closely resemble the CLR object models they need to be mapped to. So either:

- An XML Structure already exists and the CLR object model can be created (or altered) to conform to it,
- or there already is a class structure but there are few constraints on the XML to be produced.

While the library offers a measure of flexibility and it is possible to handle a few corner cases by writing code (see Handler), trying to fit together two radically different structures quickly devolves into a complex, unmaintainable and undebuggable mess, far more complicated than just using a DOM parser.

The most efficient use of the library remains providing annotations through member attributes.

```xml
<Movies Owner="Alice" >
  <Movie Title="The Fellowship of the Ring" Director="Peter Jackson" ReleaseYear="2001" Genre="Fantasy" />  
  <Movie Title="The Two Towers" Director="Peter Jackson" ReleaseYear="2002" Genre="Fantasy" Prequel="The Fellowship of the Ring" />  
  <Movie Title="The Return of the King" Director="Peter Jackson" ReleaseYear="2003" Genre="Fantasy" Prequel="The Two Towers" />  
</Movies>
```
```csharp
public class MovieCollection
{
    [XMLChild("Movie")]
    public List<Movie> Movies { get; set; } = new List<Movie>();


    [XMLAttribute("Owner")]
    public string OwnerName { get; set; }

    //Lookup function to help MapXML lookup previously loaded Movies by title
    [XMLFunction]
    public Movie? GetMovie([XMLParameter("Title")] string t)
    {
        return Movies.FirstOrDefault(m => m.Title == t);
    }
}

public class Movie
{
    public string Title { get; set; }
    public string Director { get; set; }
    public int ReleaseYear { get; set; }
    public string Genre { get; set; }

    [XMLAttribute("Prequel", DeserializationPolicy.Lookup)]
    public Movie Prequel { get; set; }
}
```

## 📦 Getting Started

To use MapXML in your project you can either install through NuGet

```sh
dotnet add package MapXML
```

or clone and compile along with your project :

```bash
git clone https://github.com/LongJSilver/MapXML.git
```
