[📋 Table of Contents](../toc.md)

---

# /who

Display the Uniface installation parameters. 

/who

## Use With

idf (Development Environment), uniface (Runtime Engine), urm (Resource Manager)

## Description

Display the Uniface defaults determined at installation time, as well as the paths established by the global assignment file USYSADM:usys.asn and the local assignment file. 

When a deployment archive is referenced in the [RESOURCES] section, and it has a version record ( uar:ver/name.ver), the contents of that record is also shown. 

## Example: /who for Classic Uniface Installation 

The following shows the output for /who from a basic Uniface Installation:

                             UNIFACE 9.6.06
    ----------------------------------------------------------------------
     
    Executable                        =  D:\Uniface\Uniface9606\common\bin\idf.exe
    Application                       =  Development Environment
    Release update                    =  9.6.06.01 ( 1125_1) - November 25, 2014
    Platform: Operating system        =  MSW: Windows 7  (W71)
     
    usysbin directory                 =  D:\Uniface\Uniface9606\common\bin\
    usysadm directory                 =  D:\Uniface\Uniface9606\uniface\adm\
    usys    directory                 =  D:\Uniface\Uniface9606\common\usys\
    working directory                 =  D:\Uniface\Uniface9606_Data\project\
     
    $RSO                              =  UOBJ.TEXT  (Objects)
    $RSO                              =  ULANA.DICT (References)
    $RSO                              =  [FILES]    (Components)
     
    $RES                              =  ULANA.DICT (References)
    $RES                              =  [FILES]    (Components)
    $RES                              =  D:\Uniface\Uniface9606\common\usys\uobj.dol
                                            Archive (uobj) created with  : 9.6.06.01 ( 1125_1)
                                            Archive (uobj) creation date : 23 Apr 2015  14:56:13
                                            Archive (uobj) creation info : Create by Object Distribution
    $RES                              =  D:\Uniface\Uniface9606\common\usys\usys.urr
                                            Archive (uana) created with  : 9.6.06.01 ( 1125_1)
                                            Archive (uana) creation date : 27 Nov 2014  12:28:58
                                            Archive (uana) creation info : Create by /URR
                                            Archive (udesc) created with  : 9.6.06.01 ( 1125_1)
                                            Archive (udesc) creation date : 27 Nov 2014  12:28:42
                                            Archive (udesc) creation info : Create by /URR
                                            Archive (usys) created with  : 9.6.06.01 ( 1125)
                                            Archive (usys) creation date : 26 Nov 2014  22:52:08
                                            Archive (usys) creation info : Create by /URR
     
    Assignment file                   =  D:\Uniface\Uniface9606\uniface\adm\usys.asn
    Assignment file                   =  D:\Uniface\Uniface9606\uniface\adm\idf.asn
     
    $SYS_charset                      =  CP1252
    $DEF_charset                      =  CP1252
    $WEB_charset                      =  CP1252
     
    (c) 2014 Uniface B.V. All rights reserved.