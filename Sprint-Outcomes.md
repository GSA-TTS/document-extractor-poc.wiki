# Sprint Outcomes
As we continue to refine our document extractor proof-of-concept, we will log summaries of our bi-weekly sprint outcomes below. 

## Sprint 1 Outcomes (March 3-14, 2025)
Goals of the sprint:

* **Accuracy Testing:** Test the accuracy of AWS Textract with three common forms in various conditions to understand how the technology works and what kind of patterns we need to improve.

* **OCR Exploration:** Review landscape of open source OCR technologies and weigh pros and cons of moving forward with Textract versus an open source option.

### Accuracy Testing
**What we did:** Ran a series of forms through the PoC and validated the extracted outputs against the fields and values in the original document.

**Document types tested:**
* W2 Wage and Tax Statement Copy B (2025)
* 1099 Non-employee Compensation (2024 Rev-1)
* DD Form 214 (2009 August)

**Conditions tested:**
* PDF (digital download)
* Printed hard copy (JPG from mobile photo)
* Printed, crumpled hard copy (JPG from mobile photo) 
<img width="650" alt="Screenshot 2025-03-14 at 1 54 05 PM" src="https://github.com/user-attachments/assets/d65c1bfc-0476-4b39-8bea-fcaeeb748432" />

_Sample documents (hard copies) used for POC testing_

**Key insights**

1. **The extractor performs well overall:** Baseline accuracy is high (average 85% for labels and 81% for values), providing a strong foundation for further refinement. Factors like PDF vs. image format or document crumpling had no significant impact on results.

1. **Relevant data should be prioritized:** The tool extracts all available data from the form, but not all of it may be relevant to users (such as website links or agency branding). Workshopping with users will help determine which fields to keep, omit, or retain as metadata.

1. **Complex layouts need additional support:** The tool performs well at recognizing form boundaries but requires additional training to handle unique layouts, such as tables, checkboxes, multi-value fields, and shaded areas.

1. **Label detection can be improved:** One of the most common errors is an inability to distinguish where a label ends and a value begins. This leads to data being pulled from incorrect or multiple areas when it should remain a single value. Conversely, data from a single value can be fragmented into multiple fields.<img width="700" alt="Screenshot 2025-03-14 at 1 42 35 PM" src="https://github.com/user-attachments/assets/a5c24b7c-007f-4fc8-9077-b3017ebba3d8" /> 

     _Examples of label detection errors from POC testing_
1. **Confidence patterns should be analyzed:** While AWS does not disclose how confidence scores are calculated, testing suggests that smaller font sizes and complex structures, such as tables, may lower confidence levels. Understanding these patterns can help refine extraction strategies.

### OCR Exploration

**What we did:** Scanned the landscape and compared three open-source OCR tools (EasyOCR, PaddleOCR and Tesseract). We’ve documented our learnings in a [downloadable spreadsheet](https://docs.google.com/spreadsheets/d/1xaPbsKhKYA4aQ2aZp2CExXjCb58HXayTlKmLIrUwl5A/edit?usp=drive_link). We implemented two of these OCR tools in addition to AWS Textract to explore their functionalities. 

**Key insights**

1. **Existing OCR solutions have varying out-of-the-box extraction capabilities:** Textract supports many different types of extraction: (standard text, forms, tables, queries, etc),  can be trained for better results,  and can guess the keys of the fields in a form. In a trial test, Textract significantly out-performed Tesseract at extracting structured data. Given Tesseract's limitations, we decided not to test other open-source tools, as Textract was already delivering strong results.

1. **Open-source offerings come with varying learning models**: Some tools have deep learning models, which can improve OCR accuracy for complex documents and handwriting. Others may allow us to bring our own models, but both of these options would require additional and extensive up-front work to get the capabilities to match Textract.  

1. **Tradeoffs exist between usage costs and cost of developer time:** Textract comes with a price per use which can be costly for a high volume of usage, compared to open-source options that do not have a price per use. Open source options, on the other hand, have less out-of-the box controls, resulting in more developer time spent up-front in building up capabilities and a higher cost of maintenance, for example, with increased costs for memory and CPU time.


1. **We will use AWS Textract for the near term:** Given our focus on demonstrating what an AI-powered-OCR with self-learning capabilities can do for document processing staff we have elected, in the short term, to keep using AWS Textract. Open-source OCR may be more cost effective in the long run, but it requires significant initial investment that we’d like to avoid, given the limited scope of our proof-of-concept. We will continue to weigh trade-offs as we gain a clearer runway of a fully operational product.