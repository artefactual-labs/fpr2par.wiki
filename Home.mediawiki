__NOTOC__

==fpr2par file-formats comments==

* Given the importance of PUIDs to the PAR API, shouldn’t the specification offer a response to “file-formats/{puid}” in addition to the current “file-formats/{guid}”? Users and systems aren’t necessarily going to know the Preservica or Archivematica GUID for a file format but will likely have the PUID handy. So: “api/par/file-formats/x-fmt/2” or api/par/fle-formats/fmt/116”.

* The Archivematica Format Policy Registry (FPR) contains rules for formats that do not have a PUID, eg. “Generic GIF, Generic JPG”. It also contains four Disk Image formats that have been assigned the PUID "archivematica-fmt/#". Rather than leaving them out altogether because they do not have a PRONOM PUID associated with them, for these, it is assumed it is appropriate to use the format: 

**<pre>{“guid” : “[Archivematica UUID]”, “name”: “Generic JPG”, “namespace” : “https://archivematica.org”}</pre> or 
**<pre>{"guid" : "[Archivematica UUID]", "name" : "archivematica-fmt/2", "namespace": "https://archivematica.org"}</pre>

* Also, how should the PAR API handle file formats that do not have a PUID, e.g. Pentax RAW, Mozilla Archive Format?

* It would be useful to see the PAR preservation-actions that are associated with a file-format. The PAR file-format object should include a preservation-actions property.

==fpr2par tools comments==
* The PAR API only returns records for enabled Rules, Tools and Commands. However, the Archivematica FPR only enables one Identification Tool at a time by default. Therefore, the FPR source data is altered for fpr2par to enable the latest version of each (Siegfried, Fido, File extension) so that each is included in Tool responses.

* It would be useful to see the PAR preservation-actions that are associated with a tool. The PAR tool object should include a preservation-actions property.


==Archivematica FPR source data comments==
* The FPR separates Identification Tools, Rules, and Commands from other FPR Tools, Rules, and Commands. In fpr2par, these have to be combined into one category for PAR API responses.

* The FPR browsing templates show all enabled and disabled Tools, Rules, and Commands. The PAR API only returns records for enabled Rules, Tools and Commands. 

* The modified-before and modified-after query parameters are enabled so that fpr2par only returns those records whose localLasModifiedDate falls before and/or after those dates. However, the fpr_format_groups and fpr_tools dataset do not have a modified_date property so this filter cannot be applied to the PAR format-families or tools response.

==fpr2par preservation-action-types==

* Archivematica performs more actions than are indicated in fpr2par's preservation-action-types API response. The expected behaviour could be that a preservation-action-types GET request returns all the action types that are performed by Archivematica. Right now, the fpr2par response to a preservation-action-types GET request is [https://github.com/artefactual-labs/fpr2par/blob/master/sourceJSON/am2par.json a list compiled in fpr2par] by: 
# using the verbatim names given to actions that have rules in the Archivematica Preservation Planning tab, 
# from FPR command_usage values, 
# and from premis:eventType values from an AM 1.11 AIP METS that went through processing with all actions enabled. 
* All are lower-cased for consistency. They have been assigned a UUID. The PAR ID name for these preservation-event-types are generated from the first three characters of the label (as per par-api.json example values).

* However, the following preservation action types are found in the PREMIS Events Vocabulary (https://www.loc.gov/standards/premis/v3/preservation-events-revision1.pdf) and are performed by Archivematica, but are not included in the list that is returned from a "preservation-action-types" GET request:

**appraisal
**compression
**decompression
**deletion
**dissemination
**encryption
**information package creation
**metadata modification
**packing
**policy assignment
**replication
**transfer

==preservation-actions outputFiles property:==

* The PAR API preservation-actions response expects the names of outputFiles. However, in the FPR these are embedded in the contents of a fpr.command.command_script value and are not stored separately. There is no consistent pattern to extrapolate from as each command script is different.

* The fpr.command does have an output_format value (sometimes with a Null value). However, it is a foreign key link to fpr.formatversion which contains a PUID but not a field with a file extension value. In fact, FPR does not record file extensions.

* Therefore, the following rough heuristic is used in fpr2par to generate values for the preservation-action outputFiles property: https://github.com/artefactual-labs/fpr2par/blob/master/fpr2par/views.py#L632-#L658

==preservation-actions inputFiles property:==

* not all fpr.command have a fpr.rule associated with them and therefore these commands (preservation-actions) have no corresponding list of input formats on which those Commands will act. Currently, fpr2par outputs "inputFiles: Null" for these. 
* For the others, it populates the preservation-actions inputFiles with the fpr.formatversions description and PUID. See https://github.com/artefactual-labs/fpr2par/blob/108e3c7c2e71dceffcf97b6a5db673cb135a3b1b/fpr2par/views.py#L610=#L626

* Event detail commands don't have fpr.rules so its difficult (impossible) to tell to which file formats or format groups they are applied to. They are associated with Tools but for 6 out of 9 FPR event_details that Tool is "echo" and for all 9 of them, an echo call is made. It's not possible to tell from the Dashboard output, METS file, or Archivematica source code, where event_detail commands are actually used. Should they be included as preservation-actions output?

==business-rules==
* fpr.rules "purpose" values can be a noun (e.g. "thumbnail") or verbs with different tenses (e.g. "preservation", "extract"). Likewise fpr.commands "description" can be a Tool name (e.g. ExifTool, FFprobe), an action description (e.g. "Get event detail text for 7z extraction"), a noun ("Ghostscript event detail"), or an action state ("Extracting RAR format"). This makes it difficult (impossible) to parse them systematically into consistent natural language statements to use as business rules, such as "For preservation of BMP files transcode to TIFF using convert" or "For PDF files use Ghostscript to write preservation event details to METS.XML "

* Event detail commands don't have rules associated with them so they are not included as PAR business rules

* We have 959 ID Rules which are all for identifying Files by file extension. So "if extension = A then format = B" should these be included as "business rules"? They have been excluded for now because of the simple level at which they are expressed.

* Some Archivematica preservation-actions are followed by other preservation-actions (e.g. verification and even_detail after normalization). There is no way to record that in a preservation-action record. But we can use the "priority" property for the "preservation-action" properties in a business-rule response to capture such an (inherent) sequence.


* In the FPR we don't have a concept of stacking one preservation action after one another (eg. a succeeding and preceding preservation action) to make it resemble something like business-rules. In PAR this can be done using the preservation-action "priority" property in business-rules. We do have that built into Archivematica processing workflows by default. Can we parse workflow.json to make inherent business rules explicit?