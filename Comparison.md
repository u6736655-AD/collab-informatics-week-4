# Week 4: XML vs JSON comparison

Team members: A D Htoo Thaw ,Khant Thu Naywin

Open `patients.xml` (Week 3 format) and `patients.json` (this week) side by side. Both files describe the same two fictional patients. Replace each `___` with your answer, then commit with the message `Complete XML vs JSON comparison`.

## 1. Identifiers and status

How does each format store a patient's `id` and `status`?

- XML: Patient id and status are stored as attributes inside the opening <patient> tag.
- JSON: Patient id and status are stored as key-value pairs (properties) inside each patient object.

## 2. Lists

How does each format store Amina Noor's list of allergies?

- XML:  Allergies are stored inside an <allergies> parent element, with each allergy represented by a separate <allergy> child element.
- JSON: Allergies are stored as an array, for example ["penicillin", "latex"].

## 3. Size

Copy the numbers from the **XML vs JSON size** panel on your live site.

- patients.xml: ___ 912 characters
- patients.json: ___ 919 characters
- patients.json minified: 565 characters

Why is the indented JSON file larger than the minified version, and which one would a web API usually send?

JSON does not need &amp; for an ampersand. We can write "Sepsis & dehydration" directly.
Inside a JSON string, quotation marks ("), backslashes (\), and control characters such as newlines and tabs must be escaped.

## 4. Special characters
 
In Week 3 you had to write `&amp;` for the ampersand in "Sepsis & dehydration". What does JSON need for the same text? Which characters must be escaped inside a JSON string?

Ans:

JSON does not need &amp; for an ampersand. We can write "Sepsis & dehydration" directly.

Inside a JSON string, quotation marks ("), backslashes (\), and control characters such as newlines and tabs must be escaped.
 
___
 
## 5. Each student explains one nested value
 
Write the full path from the top of `patients.json` to one nested value, and the value it returns. Example: `clinic.patients[0].contact.phone` returns `"555-0142"`. Each student picks a different value.
 
| Student | Path | Value |

| --- | --- | --- |

| AD Htoo Thaw | clinic.patients[0].allergies[0] | "penicillin" |

| AD Htoo Thaw | clinic.patients[0].observations[1].value | 39.1 |

| Khant Thu Nay Win | clinic.patients[1].contact.preferredLanguage | "English" |
 
## 6. Which format would you choose?
 
In one or two sentences: when would your team pick JSON, and when would you still pick XML?
 
Ans:Our team would choose JSON for most modern web applications and APIs because it is lightweight, easy to read, and works well with JavaScript. However, we would still choose XML when working with systems that require XML or when structured document markup is important.

___

 