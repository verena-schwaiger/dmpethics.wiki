## Explanation
The following queries have been designed to prove functionality of the installed Semantic MediaWiki with the necessary ontology properties. 

## Recommended Prefix
This prefix should be changed in all queries according to the install location on the server.
<pre>
@PREFIX w : &lt;http://localhost/smw/index.php/Special:URIResolver/> .
</pre>


## Predicates 
You will have to substitute all colons in the predicate with <code>-3A</code> when applying the queries on a Semantic MediaWiki with RDFIO.

List of useful predicates:

| Predicate | Property | Explanation |
| ------------- | ------------- | ------------- |
| w:Property-3ADuo-3Ais_about | Duo:is about | Topics, keywords
| w:Property-3AMaeo-3AFileType| Maeo:FileType | File type (consent form, ...)
| w:Property-3AMaeo-3AhasDecision| Maeo:hasDecision| Approval decision (approved, pending, rejected)
| w:Property-3AMaeo-3AhasEthicalConcern| Maeo:hasEthicalConcern| Potential ethical concerns (prisoners, minors, ...)
| w:Property-3A-Maeo-3AhasPID| Maeo:hasPID| PID
| w:Property-3AOcre-3Aexecuted_at| Ocre:executed at | Institution names (universities, hospitals, ...)
| w:Property-3AOcre-3Ahas_actor| Ocre:has actor| Involved researchers, assistants,...
| w:Property-3AOcre-3Ahas_country| Ocre:has country | Involved country


## Example queries
### 1. For a given ethical concern, the studies that are associated with it 
Searching for all studies that have the ethical concern "prisoners" listed. Only exact matches are listed:
<pre>
 @PREFIX w : &lt;http://localhost/smw/index.php/Special:URIResolver/> .
 SELECT *
 WHERE { ?s w:Property-3AMaeo-3AhasEthicalConcern "prisoners" }
</pre> 


Using regex to search for all studies that have ethical concerns listed that contain the term "prison" (case-insensitive). This will return "prisoners", "prison", "prisoner", "Prison", "PRISON", etc:
<pre>
 @PREFIX w : &lt;http://localhost/smw/index.php/Special:URIResolver/> .
 SELECT *
 WHERE { ?s w:Property-3AMaeo-3AhasEthicalConcern ?o .FILTER regex(str(?o), "prison", "i") . }
</pre> 


### 2. For a given topic/keyword, the potential ethical concerns related to it
Given the topic "test", list all studies and the ethical concerns associated with it:
<pre>
 @PREFIX w : &lt;http://localhost/smw/index.php/Special:URIResolver/> .
 SELECT ?study ?concern
 WHERE { ?s w:Property-3ADuo-3Ais_about "test".
         ?study w:Property-3AMaeo-3AhasEthicalConcern ?concern
 }
</pre>


### 3. For a given institution and ethical concern, the application status of associated studies
Given the concern "prisoners" and the institution "RWTH Aachen", show all studies and their approval status if they were conducted at "RWTH Aachen" and were about prisoners.
<pre>
 @PREFIX w : &lt;http://localhost/smw/index.php/Special:URIResolver/> .
 SELECT ?study ?status
 WHERE { ?i w:Property-3AOcre-3Aexecuted_at "RWTH Aachen".
         ?c w:Property-3AMaeo-3AhasEthicalConcern ?o .FILTER regex(str(?o), "prison", "i").
         ?study w:Property-3AMaeo-3AhasDecision ?status
 }
</pre>


### 4. For a given PID, the pages and/or files associated with it 
Both existing application PIDs and file PIDs (in this example with the PID "74-1106") can be searched with this query:
<pre>
 @PREFIX w : &lt;http://localhost/smw/index.php/Special:URIResolver/> .
 SELECT ?page
 WHERE { ?page w:Property-3A-Maeo-3AhasPID "74-1106"
}
</pre>


### 5. For a given ethical concern, the files associated with it 
Given the concern "prison" and similar, show all files that belong to studies that are associated with this concern.
<pre>
 @PREFIX w : &lt;http://localhost/smw/index.php/Special:URIResolver/> .
 SELECT ?file
 WHERE { ?c w:Property-3AMaeo-3AhasEthicalConcern ?o .FILTER regex(str(?o), "prison", "i").
         ?file w:Property-3AMaeo-3AFileType ?v
}
</pre>


### 6. For a given document type, show all files 
With this query, all documents related to "consent" can be searched.
<pre>
 @PREFIX w : &lt;http://localhost/smw/index.php/Special:URIResolver/> .
 SELECT ?file
 WHERE { ?file w:Property-3AMaeo-3AFileType ?o .FILTER regex(str(?o), "consent", "i") 
}
</pre>