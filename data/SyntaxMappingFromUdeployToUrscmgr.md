[📋 Table of Contents](../toc.md)

---

# Syntax Mapping From udeploy to urm 

The Uniface Resource Manager provides more functionality and a different syntax than the Deployment Utility. 

The following table shows the syntax required to perform the same actions available using the Deployment Utility (udepoy) with the Resource Manager (urm). For information on the other operations that can be performed with urm, see urm.

Table 1. Syntax for udeploy and urm udeploy | urm  
---|---  
udeploy /abt | urm /who  
udeploy /hlp | urm help  
udeploy /uar=ArchiveFile | urm install ArchiveFile -all  
udeploy /uar=ArchiveFile /asn=AssignmentFile | urm /asn=AssignmentFile  
udeploy /uar=ArchiveFile /dir=WorkingDirectory | urm /dir=WorkingDirectory  
udeploy /uar=ArchiveFile /log=LogonParams | urm /log=LogonParameters  
udeploy /uar=ArchiveFile /lst | urm show ArchiveFile -sll  
udeploy /uar=ArchiveFile /rme | urm copy ArchiveFile:uni/*.rme *.rme   
udeploy /uar=ArchiveFile /sil | urm -silent   
udeploy /uar=ArchiveFile /ual | urm /plg=ArchiveFile.ual Install ArchiveFile -all  
udeploy /uar=ArchiveFile /ver | urm show ArchiveFile -version