# Examples

## Documentation

[Springer Docs](https://dev.springernature.com/restfuloperations)

There is a little link saying "next section" at the bottom of the page content, easy to miss.

## Get Records by Title
### Request
```
GET http://api.springernature.com/metadata/json?q=user%20experience&api_key=<key>
```
### Response
```json
{
  "apiMessage": "This JSON was provided by Springer Nature",
  "query": "user experience",
  "apiKey": "<key>",
  "result": [
    {
      "total": "565923",
      "start": "1",
      "pageLength": "10",
      "recordsDisplayed": "10"
    }
  ],
  "records": [
    {
      "contentType": "Chapter",
      "identifier": "doi:10.1007/978-3-319-01904-8_6-1",
      "url": [
        {
          "format": "",
          "platform": "",
          "value": "http://dx.doi.org/10.1007/978-3-319-01904-8_6-1"
        }
      ],
      "title": "Human-Centered Design and Smart Homes: How to Study and Design for the Home Experience?",
      "creators": [
        {
          "creator": "Eggen, Berry"
        },
        {
          "creator": "Hoven, Elise"
        },
        {
          "creator": "Terken, Jacques"
        }
      ],
      "publicationName": "Handbook of Smart Homes, Health Care and Well-Being",
      "openaccess": "false",
      "doi": "10.1007/978-3-319-01904-8_6-1",
      "publisher": "Springer",
      "publicationDate": "2021-01-01",
      "publicationType": "Book",
      "printIsbn": "",
      "electronicIsbn": "978-3-319-01904-8",
      "isbn": "",
      "genre": "ReviewPaper",
      "copyright": "©2021 Springer International Publishing Switzerland",
      "abstract": "The focus of this chapter is on designing for smart homes. The perspective will be user-driven design research. The chapter starts with a context analysis of the home environment. This analysis shows that, from a user perspective, home is about emotions and not about the physical house with all its smart applications. It is this “home experience” designers have to design for. The core of the chapter consists of the description of three big challenges that modern designers (need to) face when designing or studying smart home environments. These challenges are linked to existing and future design paradigms. The following challenges are addressed: (1) What makes a worthwhile user experience? (2) How to design for user experience? (3) How to design for user experiences that can be seamlessly integrated in everyday life? The chapter concludes with a summary of the main insights that emerge from current design research practice facing these challenges."
    },
    ...
  ]
}
```