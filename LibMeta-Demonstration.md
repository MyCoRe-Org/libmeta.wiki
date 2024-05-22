Demonstration: How to use the APIs ...
=====================================
Example
-------

This simplified version of the bibliographic record, describing the first specification of the MARC II
format, will be used to demonstrate different features of the LibMeta Java library.

|   |   |
|---|---|
| Personal name: | Avram, Henriette D. |
| Main title:    | The MARC II format : a communications format for bibliographic data |
| Published:     | Washington : Information Systems Office, Library of Congress, 1968
| LCCN Permalink:| https://lccn.loc.gov/68061408 |

#### Example in MARCXML
```xml
<?xml version="1.0" encoding="UTF-8"?>
<record xmlns="http://www.loc.gov/MARC21/slim">
  <leader>01571cam a2200385 a 4500</leader>
  <controlfield tag="001">288783</controlfield>
  <datafield ind1="1" ind2=" " tag="100">
    <subfield code="a">Avram, Henriette D.</subfield>
  </datafield>
  <datafield ind1="1" ind2="4" tag="245">
    <subfield code="a">The MARC II format</subfield>
    <subfield code="b">a communications format for bibliographic data</subfield>
  </datafield>
  <datafield ind1=" " ind2=" " tag="260">
    <subfield code="a">Washington</subfield>
    <subfield code="b">Information Systems Office, Library of Congress</subfield>
    <subfield code="c">1968</subfield>
  </datafield>
  <datafield ind1=" " ind2="0" tag="650">
    <subfield code="a">Exchange of bibliographic information</subfield>
    <subfield code="z">United States</subfield>
  </datafield>
</record>
```
Read, Write and Convert Data
-----------------------------
Example
Processor classes read metadata objects from various sources (e.g. InputStream, URL,
String, XML Node) and write them to various targets (e.g. OutputStream, String, XML
Node). If applicable, multiple formats are supported (e.g. XML and JSON for MARC).

``` java
public String convertMarcXMLtoJSON() {
    URI marcURI = URI.create("https://lccn.loc.gov/68061408/marcxml");
    MarcRecord marc = MarcXMLProcessor.getInstance().unmarshal(marcURI.toURL());
    return MarcJSONProcessor.getInstance().marshalToString(marc);
}
```

#### Result in JSON
``` json
[ ["LDR",null,null,"_","01571cam a2200385 a 4500"],
  ["001",null,null,"_","288783"],
  ["100","1"," ","a","Avram, Henriette D."],
  ["245","1","4","a","The MARC II format",
                 "b","a communications format for bibliographic data",
  ["260"," "," ","a","Washington",
                 "b","Information Systems Office, Library of Congress",
                 "c","1968"],
  ["650"," ","0","a","Exchange of bibliographic information",
                 "z","United States"] ]
```

Query and Update Metadata
--------------------------
Metadata fields are implemented as POJOs (Plain Old Java Objects). Their content
can be modified via setter and getter methods. Utility classes contain methods to
query particular fields from the metadata object.

``` java
public void updateMODS() {
    Mods mods = MODSXMLProcessor.getInstance().unmarshal(
                  URI.create("https://lccn.loc.gov/68061408/mods").toURL());
    Name name = MODSQuery.streamFilteredContent(mods, Name.class)
                  .filter(n -> MODSQuery.streamFilteredContent(n, NamePart.class)
                  .anyMatch(p -> p.getContent().contains("Avram")))
                  .findFirst().get();
    name.setType(NameType.PERSONAL);
    name.setAuthorityURI("http://viaf.org");
    name.setValueURI("http://viaf.org/viaf/18236820");
    name.getContent().clear();
    name.getContent().add(NamePart.builder()
            .type(NamePartType.GIVEN).content("Henriette D.").build());
    name.getContent().add(NamePart.builder()
            .type(NamePartType.FAMILY).content("Avram").build());
    name.getContent().add(NamePart.builder()
            .type(NamePartType.DATE).content("1919-2006").build());
    name.getContent().add(NameIdentifier.builder().type("wikidata")
            .content("https://www.wikidata.org/wiki/Q10953").build());
    name.getContent().add(Affiliation.builder()
            .content("Library of Congress").build());
    System.out.println(MODSXMLProcessor.getInstance().marshalToString(mods));
}
```
#### Result as MODS

``` xml
<mods:name type="personal" usage="primary" authorityURI="http://viaf.org"
      valueURI="http://viaf.org/viaf/18236820">
    <mods:namePart type="given">Henriette D.</mods:namePart>
    <mods:namePart type="family">Avram</mods:namePart>
    <mods:namePart type="date">1919-2006</mods:namePart>
    <mods:nameIdentifier type="wikidata">https://www.wikidata.org/wiki/Q10953</mods:nameIdentifier>
    <mods:affiliation>Library of Congress</mods:affiliation>
</mods:name>
```

Builder-API
-----------
Builder classes implementing the Builder Design Pattern can be used to create new
metadata objects in a very compact and efficient way.

``` java
public Mods createMODS() {
    return Mods.builder()
        .addContent(TitleInfo.builder()
            .addContent(NonSort.builder().content("The ").build())
            .addContent(Title.builder().content("MARC II format").build())
            .addContent(SubTitle.builder()
                .content("a communications format for bibliographic data").build())
            .build())
        .addContent(Name.builder()
            .type(NameType.PERSONAL).usage(Usage.PRIMARY)
            .addContent(NamePart.builder().content("Avram, Henriette D.").build())
            .build())
        .addContent(OriginInfo.builder()
            .addContent(Issuance.MONOGRAPHIC)
            .addContent(Place.builder()
                .addContent(PlaceTerm.builder()
                    .type(CodeOrText.TEXT)
                    .content("Washington").build())
                .build())
            .addContent(Agent.builder()
                .addContent(NamePart.builder()
                    .content("Information Systems Office, Library of Congress").build())
                .build())
            .addContent(DateIssued.builder().content("1968").build())
            .build())
        .build();
}
```
#### Result as MODS
``` xml
<mods version="3.8" xmlns="http://www.loc.gov/mods/v3">
    <titleInfo>
       <nonSort xml:space="preserve">The </nonSort>
       <title>MARC II format</title>
       <subTitle>a communications format for bibliographic data</subTitle>
    </titleInfo>
    <name type="personal" usage="primary">
       <namePart>Avram, Henriette D.</namePart>
     </name>
     <originInfo>
        <issuance>monographic</issuance>
        <place><placeTerm type="text">Washington</placeTerm></place>
        <agent>
            <namePart>Information Systems Office, Library of Congress</namePart>
        </agent>
        <dateIssued>1968</dateIssued>
     </originInfo>
</mods>
```
