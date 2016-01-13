## Medical record information
**uid**: Hash generated unique ID as a *string*. <br>
**medrec**: Medical record number/ID as a *string*. <br>
**SEX**: Sex *factor* M/F. <br>
**height_raw**: *String* representing height as entered by collector. <br>
**height**: Height in meters calculated from **height_raw** as a *string*. <br>
**weight_raw**: *String* representing weight as entered by collector. <br>
**weight**: Weight in kilograms calculated from **weight_raw** as a *string*. <br>
**collector**: Name of data collector/editor as a *string*. <br>
**location**: Location data was obtained from as a *string*. <br>
**tstamp**: Timestamp automatically generated at time of collection. <br>
**birth**: Date of birth. <br>
**image**: Date of image. <br>
**aged**: Days between **birth** and **image** calculated automatically. <br>
**agey**: Age in years calculated automatically from **birth** and **image**. <br>
**COD**: Cause of death as a *string*. <br>
**MOD**: Manner of death as a *string*. <br>
    
## Long bone measurements
### Femur
**FDL**: Femur diaphysial length in millimeters as a *numeric*. <br>
**FMSB**: Femur mid-shaft breadth in millimeters as a *numeric*. <br>
**FDB**: Femur distal breadth in millimeters as a *numeric*. <br>
**FCB**: Femur cortical breadth in millimeters as a *numeric*. <br>
**FIB**: Femur intermedullary breadth in millimeters as a *numeric*. <br>
### Tibia
**TDL**: Tibia diaphysial length in millimeters as a *numeric*. <br>
**TPB**: Tibia proximal breadth in millimeters as a *numeric*. <br>
**TMSB**: Tibia mid-shaft breadth in millimeters as a *numeric*. <br>
**TDB**: Tibia distal breadth in millimeters as a *numeric*. <br>
### Fibula
**FBDL**: Fibula diaphysial length in millimeters as a *numeric*. <br>
### Humerus
**HDL**: Humerus diaphysial length in millimeters as a *numeric*. <br>
**HPB**: Humerus proximal breadth in millimeters as a *numeric*. <br>
**HMSB**: Humerus mid-shaft breadth in millimeters as a *numeric*. <br>
**HDB**: Humerus distal breadth in millimeters as a *numeric*. <br>
**HCB**: Humerus cortical breadth in millimeters as a *numeric*. <br>
**HIB**: Humerus intermedullary breadth in millimeters as a *numeric*. <br>
### Radius
**RDL**: Radius diaphysial length in millimeters as a *numeric*. <br>
**RPB**: Radius proximal breadth in millimeters as a *numeric*. <br>
**RMSB**: Radius mid-shaft breadth in millimeters as a *numeric*. <br>
**RDB**: Radius distal breadth in millimeters as a *numeric*. <br>
### Ulna
**UDL**: Ulna diaphysial length in millimeters as a *numeric*. <br>
**UMSB**: Ulna mid-shaft breadth in millimeters as a *numeric*. <br>

## Dentition
### Maxillary
**max_M1**: Maxillary first molar scored as a *factor (1-13)*. <br>
**max_M1_side**: Maxillary first molar side as a *factor (mixed, left, right)*. <br>
**max_M2**: Maxillary second molar scored as a *factor (1-13)*. <br>
**max_M2_side**: Maxillary second molar side as a *factor (mixed, left, right)*. <br>
**max_M3**: Maxillary third molar scored as a *factor (1-13)*. <br>
**max_M3_side**: Maxillary third molar side as a *factor (mixed, left, right)*. <br>
**max_PM1**: Maxillary first premolar scored as a *factor (1-13)*. <br>
**max_PM1_side**: Maxillary first premolar side as a *factor (mixed, left, right)*. <br>
**max_PM2**: Maxillary second premolar scored as a *factor (1-13)*. <br>
**max_PM2_side**: Maxillary second premolar side as a *factor (mixed, left, right)*. <br>
**max_C**: Maxillary canine scored as a *factor (1-13)*. <br>
**max_C_side**: Maxillary canine side as a *factor (mixed, left, right)*. <br>
**max_I1**: Maxillary first incisor scored as a *factor (1-13)*. <br>
**max_I1_side**: Maxillary first incisor side as a *factor (mixed, left, right)*. <br>
**max_I2**: Maxillary second incisor scored as a *factor (1-13)*. <br>
**max_I2_side**: Maxillary second incisor side as a *factor (mixed, left, right)*. <br>
### Mandibular
**man_M1**: Mandibular first molar scored as a *factor (1-13)*. <br>
**man_M1_side**: Mandibular first molar side as a *factor (mixed, left, right)*. <br>
**man_M2**: Mandibular second molar scored as a *factor (1-13)*. <br>
**man_M2_side**: Mandibular second molar side as a *factor (mixed, left, right)*. <br>
**man_M3**: Mandibular third molar scored as a *factor (1-13)*. <br>
**man_M3_side**: Mandibular third molar side as a *factor (mixed, left, right)*. <br>
**man_PM1**: Mandibular first premolar scored as a *factor (1-13)*. <br>
**man_PM1_side**: Mandibular first premolar side as a *factor (mixed, left, right)*. <br>
**man_PM2**: Mandibular second premolar scored as a *factor (1-13)*. <br>
**man_PM2_side**: Mandibular second premolar side as a *factor (mixed, left, right)*. <br>
**man_C**: Mandibular canine scored as a *factor (1-13)*. <br>
**man_C_side**: Mandibular canine side as a *factor (mixed, left, right)*. <br>
**man_I1**: Mandibular first incisor scored as a *factor (1-13)*. <br>
**man_I1_side**: Mandibular first incisor side as a *factor (mixed, left, right)*. <br>
**man_I2**: Mandibular second incisor scored as a *factor (1-13)*. <br>
**man_I2_side**: Mandibular second incisor side as a *factor (mixed, left, right)*. <br>

## epiphyseal fusion and ossification
### Femur
FH_EF
FGT_EF
FLT_EF
FDE_EF
### Tibia
TPE_EF
TDE_EF
### Fibula
FBPE_EF
FBDE_EF
### Humerus
HH_Oss
HGT_Oss
HLT_Oss
HPE_EF
HC_Oss
HT_Oss
HLE_Oss
HCE1_EF
HCE2_EF
HDE_EF
HME_EF
### Radius
RPE_EF
RDE_EF
### Ulna
UPE_EF
UDE_EF
### Other
CT_EF
CC_Oss
TC_Oss
ISPR_EF
ILIS_EF
PC_Oss