### [NIFTI](http://nifti.nimh.nih.gov/)
* NIFTI-1 (.nii and .nii.gz)
* NIFTI-2 (.nii and .nii.gz)


### [DICOM](http://dicom.nema.org/)
Uncompressed:
* 1.2.840.10008.1.2 (Implicit VR Little Endian)
* 1.2.840.10008.1.2.1 (Explicit VR Little Endian)
* 1.2.840.10008.1.2.2 (Explicit VR Big Endian)

Compressed:
* 1.2.840.10008.1.2.1.99 (Deflated Explicit VR Little Endian)
* 1.2.840.10008.1.2.4.50 (JPEG Baseline (Process 1) Lossy JPEG 8-bit)
* 1.2.840.10008.1.2.4.51 (JPEG Baseline (Processes 2 & 4) Lossy JPEG 12-bit)
* 1.2.840.10008.1.2.4.57 (JPEG Lossless, Nonhierarchical (Processes 14))
* 1.2.840.10008.1.2.4.70 (JPEG Lossless, Nonhierarchical (Processes 14 [Selection 1]))
* 1.2.840.10008.1.2.4.80 (JPEG-LS Image Compression (Lossless Only))
* 1.2.840.10008.1.2.4.81 (JPEG-LS Image Compression)
* 1.2.840.10008.1.2.4.90 (JPEG 2000 Image Compression (Lossless Only))
* 1.2.840.10008.1.2.4.91 (JPEG 2000 Image Compression)
* 1.2.840.10008.1.2.5 (RLE Lossless)

### [GIFTI](https://www.nitrc.org/projects/gifti/)
* .surf.gii (ASCII, Base64, and GZIP-Base64)
  * GIFTI data must contain vertices and triangle indices
  * GIFTI data may optionally contain color data

### [VTK](http://www.vtk.org/wp-content/uploads/2015/04/file-formats.pdf)
* .vtk (ASCII and binary)

### [Mango Surface](http://rii.uthscsa.edu/mango/mango_surface_spec.html)
* .surf (v1.4 & v1.5)