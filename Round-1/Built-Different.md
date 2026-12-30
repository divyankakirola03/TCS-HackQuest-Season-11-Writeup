# Built Different — Image Forensics, EXIF Metadata and Steganography Investigation

## 1. Challenge Overview

**Challenge Category:** Digital Forensics / Image Analysis

**Challenge Name:** Built Different

Built Different was an image-based digital forensics challenge that involved examining a provided JPG image to identify potentially hidden information.

The investigation focused on visually inspecting the image, examining its metadata and considering whether additional information could be embedded within the image using steganography or other image-based techniques.

The provided image contained a LEGO-style character holding a trophy.

Although the image could be viewed normally, the investigation required looking beyond its visible appearance and considering other sources of information that might be present within the file.

---

## 2. Objective

The primary objectives of the investigation were:

- Extract and examine the provided JPG image.
- Visually inspect the image for unusual elements.
- Examine its metadata and EXIF information.
- Investigate whether additional information might be embedded within the image.
- Consider possible steganographic techniques.
- Determine whether the available evidence was sufficient to establish the required information.

---

## 3. Tools and Techniques

| Tool / Technique | Purpose |
|---|---|
| Image Viewer | Visual inspection of the JPG image |
| EXIF Analysis | Examining image metadata |
| Metadata Inspection | Identifying additional file information |
| Steganography Analysis | Considering possible hidden data |
| File Analysis | Examining the image file structure |
| Digital Forensics | Investigating potentially embedded information |

---

## 4. Initial Image Examination

I started by extracting the provided ZIP archive and locating the JPG image.

The first stage involved opening the image and visually examining its contents.

The image showed a LEGO-style character holding a trophy.

During the initial examination, I focused on identifying whether any unusual visual elements, inconsistencies or suspicious details were present.

Visual inspection is an important first step in image forensics because some forms of hidden information may be indicated by unusual image characteristics.

However, the absence of visible anomalies does not establish that an image contains no hidden information.

---

## 5. Understanding Image Metadata

Image files can contain metadata that provides information about the image and how it was created or processed.

Depending on the file format and software used, metadata may include:

- Image dimensions.
- File creation information.
- Camera or device details.
- Software information.
- Orientation.
- Colour profile.
- EXIF attributes.

Metadata can provide useful investigative context even when the visible image does not reveal anything unusual.

---

## 6. EXIF Metadata Analysis

EXIF stands for Exchangeable Image File Format.

It is a standard used to store metadata within image files.

EXIF information is commonly associated with photographs captured using digital cameras and smartphones.

Some common EXIF fields include:

| EXIF Field | Description |
|---|---|
| Make | Camera manufacturer |
| Model | Camera or device model |
| DateTimeOriginal | Original capture timestamp |
| Orientation | Image orientation |
| ImageWidth | Image width |
| ImageLength | Image height |
| Software | Software used to process the image |
| GPSInfo | Geographical information, if present |

During the investigation, I examined the image metadata and available EXIF information to determine whether additional information had been embedded within the file.

This was important because metadata can sometimes reveal information that is not visible when viewing the image normally.

---

## 7. Understanding Steganography

Steganography is the practice of concealing information within another medium so that the existence of the hidden information is not immediately apparent.

In digital image steganography, information may be embedded within image data without producing obvious visual changes.

Common image steganography techniques include:

### 7.1 Least Significant Bit (LSB) Steganography

LSB steganography involves modifying the least significant bits of image pixel values to encode hidden information.

Because these changes can be very small, they may not be noticeable during normal visual inspection.

### 7.2 Metadata-Based Data Hiding

Information may also be stored within metadata fields associated with an image.

Examining EXIF and other metadata can therefore be useful during an investigation.

### 7.3 Appended Data

Sometimes additional information may be appended to an image file beyond its normal image data.

Examining the file structure and identifying unexpected trailing data can help investigate this possibility.

### 7.4 Embedded Information

Image files may contain additional information within their internal structures or associated data segments.

Understanding the image format is important when examining these possibilities.

**Note:** These are general image-forensics techniques considered during the investigation. The exact technique used to conceal the challenge information was not established.

---

## 8. Investigation Approach

The investigation followed a systematic process.

### Stage 1: File Extraction

I extracted the ZIP archive and located the provided JPG image.

### Stage 2: Visual Examination

I opened the image and examined its visible contents for unusual elements.

### Stage 3: Metadata Examination

I inspected the available image metadata and EXIF information to determine whether any additional information was present.

### Stage 4: Steganography Consideration

I considered whether the image could contain hidden information through steganography or other image-based techniques.

### Stage 5: Further Investigation

The available examination did not reveal a readable flag or establish the exact extraction method.

Additional analysis of the original challenge description or further hints would therefore be necessary to establish the correct recovery procedure.

---

## 9. Python Demonstration — Reading Image Metadata

The following example demonstrates how image metadata can be examined using Python and Pillow.

```python
from PIL import Image
from PIL.ExifTags import TAGS

image_path = "sample.jpg"

image = Image.open(image_path)

print("Image Format:", image.format)
print("Image Size:", image.size)
print("Image Mode:", image.mode)

# Extract available EXIF information
exif_data = image.getexif()

print("\nEXIF Metadata:")

for tag_id, value in exif_data.items():

    tag_name = TAGS.get(tag_id, tag_id)

    print(f"{tag_name}: {value}")
```

### Code Explanation

1. Import the Pillow image-processing library.
2. Open the JPG image.
3. Examine its format, dimensions and colour mode.
4. Extract available EXIF information.
5. Convert numeric EXIF tag identifiers into readable names.
6. Display the metadata fields.

**Note:** This is a general metadata-inspection example and does not reproduce the original challenge's extraction process.

---

## 10. Investigation Observations

Some important observations during the investigation included:

- The provided JPG image contained a LEGO-style character holding a trophy.
- Visual inspection was necessary to understand the image's contents.
- EXIF metadata provided another possible source of investigative information.
- The possibility of steganography needed to be considered separately from ordinary metadata inspection.
- The available examination did not establish a readable flag or a confirmed extraction technique.

---

## 11. Limitations and Further Investigation

The investigation did not establish the exact method through which the required challenge information could be recovered.

Further examination would be required to investigate possibilities such as:

- Detailed pixel-level analysis.
- LSB-based steganography detection.
- Image file structure inspection.
- Identification of appended data.
- Examination of unusual metadata fields.
- Analysis using specialised steganography tools.

These techniques represent possible future investigation directions rather than confirmed steps performed during the challenge.

---

## 12. Key Learnings

**Image Forensics:** Understanding how digital images can be examined beyond their visible contents.

**EXIF Metadata:** Learning how image metadata can provide additional investigative information.

**Steganography:** Understanding different techniques used to conceal information within digital images.

**File Structure Analysis:** Recognising the importance of examining the internal structure of image files.

**Digital Investigation:** Understanding why multiple analytical techniques may be required to investigate a single digital artefact.

**Evidence-Based Reporting:** Distinguishing confirmed observations from assumptions and unverified findings.

---

## 13. Conclusion

Built Different provided an opportunity to explore image forensics and understand how digital images can be examined for potentially hidden information.

The investigation involved extracting the provided JPG image, visually examining its contents and inspecting the available EXIF metadata.

I also considered whether steganography or other image-based techniques could be used to conceal additional information.

Although the exact extraction method was not established, the challenge reinforced the importance of examining digital images through multiple investigative approaches.

The most important takeaway was understanding that visual inspection alone is not sufficient when conducting image-based forensic investigations. Metadata analysis, file structure examination and steganography detection can provide additional investigative perspectives.

---

**Documentation Note:** The exact extraction method and recovery procedure were not established during the documented investigation. No unverified solution or extraction result has been presented as a confirmed finding.

**Disclaimer:** Original competition flags, restricted challenge artefacts and sensitive information are intentionally excluded.
