# Changelog

## 0.1.0

### New
- First release of the NC1 (DSTV) Exporter for SolidCraft 0.54.0 and later.
- Writes a steel plate design as a DSTV NC file: the outline, cut-outs, round holes and slots on the front face, with arcs.
- Writes the file's own header sizes back while the plate is still the size the importer built, and the solid's sizes after an edit.
- Writes the header and markings the NC1 Importer kept.
- Refuses a design that is not one plate, with the reason.
