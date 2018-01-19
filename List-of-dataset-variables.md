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
**FDL**: Femur diaphyseal length in millimeters as a *numeric*. <br>
**FMSB**: Femur mid-shaft breadth in millimeters as a *numeric*. <br>
**FDB**: Femur distal breadth in millimeters as a *numeric*. <br>
**FCB**: Femur cortical breadth in millimeters as a *numeric*. <br>
**FIB**: Femur intermedullary breadth in millimeters as a *numeric*. <br>
### Tibia
**TDL**: Tibia diaphyseal length in millimeters as a *numeric*. <br>
**TPB**: Tibia proximal breadth in millimeters as a *numeric*. <br>
**TMSB**: Tibia mid-shaft breadth in millimeters as a *numeric*. <br>
**TDB**: Tibia distal breadth in millimeters as a *numeric*. <br>
### Fibula
**FBDL**: Fibula diaphyseal length in millimeters as a *numeric*. <br>
### Humerus
**HDL**: Humerus diaphyseal length in millimeters as a *numeric*. <br>
**HPB**: Humerus proximal breadth in millimeters as a *numeric*. <br>
**HMSB**: Humerus mid-shaft breadth in millimeters as a *numeric*. <br>
**HDB**: Humerus distal breadth in millimeters as a *numeric*. <br>
**HCB**: Humerus cortical breadth in millimeters as a *numeric*. <br>
**HIB**: Humerus intermedullary breadth in millimeters as a *numeric*. <br>
### Radius
**RDL**: Radius diaphyseal length in millimeters as a *numeric*. <br>
**RPB**: Radius proximal breadth in millimeters as a *numeric*. <br>
**RMSB**: Radius mid-shaft breadth in millimeters as a *numeric*. <br>
**RDB**: Radius distal breadth in millimeters as a *numeric*. <br>
### Ulna
**UDL**: Ulna diaphyseal length in millimeters as a *numeric*. <br>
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

## Epiphyseal fusion and ossification
### Femur
**FH_EF**: Femoral head fusion scored as a *factor (0-4)*. <br>
**FGT_EF**: Greater trochanter fusion scored as a *factor (0-4)*. <br>
**FLT_EF**: Lesser trochanter fusion scored as a *factor (0-4)*. <br>
**FDE_EF**: Distal epiphysis fusion scored as a *factor (0-4)*. <br>
### Tibia
**TPE_EF**: Proximal epiphysis fusion scored as a *factor (0-4)*. <br>
**TDE_EF**: Distal epiphysis fusion scored as a *factor (0-4)*. <br>
### Fibula
**FBPE_EF**: Proximal epiphysis fusion scored as a *factor (0-4)*. <br>
**FBDE_EF**: Distal epiphysis fusion scored as a *factor (0-4)*. <br>
### Humerus
**HH_Oss**: Humeral head ossification scored as a *factor (0-1)* indicating absence or presence. <br>
**HGT_Oss**: Greater tubercle ossification scored as a *factor (0-1)* indicating absence or presence. <br>
**HLT_Oss**: Lesser tubercle ossification scored as a *factor (0-1)* indicating absence or presence. <br>
**HPE_EF**: Proximal epiphysis fusion scored as a *factor (0-4)*. <br>
**HC_Oss**: Capitulum ossification scored as a *factor (0-1)* indicating absence or presence. <br>
**HT_Oss**: Trochlea ossification scored as a *factor (0-1)* indicating absence or presence. <br>
**HLE_Oss**: Lateral epicondyle ossification scored as a *factor (0-1)* indicating absence or presence. <br>
**HCE1_EF**: Composite epiphysis 1 ossification scored as a *factor (0-1)* indicating unfused or fusing/fused. <br>
**HCE2_EF**: Composite epiphysis 2 ossification scored as a *factor (0-1)* indicating unfused or fusing/fused. <br>
**HDE_EF**: Distal epiphysis fusion scored as a *factor (0-4)*. <br>
**HME_EF**: Medial epicondyle fusion scored as a *factor (0-4)*. <br>
### Radius
**RPE_EF**: Proximal epiphysis fusion scored as a *factor (0-4)*. <br>
**RDE_EF**: Distal epiphysis fusion scored as a *factor (0-4)*. <br>
### Ulna
**UPE_EF**: Proximal epiphysis fusion scored as a *factor (0-4)*. <br>
**UDE_EF**: Distal epiphysis fusion scored as a *factor (0-4)*. <br>
### Other
**CT_EF**: Calcaneal tuberosity fusion scored as a *factor (0-4)*. <br>
**CC_Oss**: Carpal ossification count scored as a *factor (0-8)*. <br>
**TC_Oss**: Tarsal ossification count scored as a *factor (0-7)*. <br>
**ISPR_EF**: Ischio-pubic ramus fusion scored as a *factor (0-2)*. <br>
**ILIS_EF**: Ilium-ischium ramus fusion scored as a *factor (0-2)*. <br>
**PC_Oss**: Patella ossification scored as a *factor (0-1)* indicating absence or presence. <br> 