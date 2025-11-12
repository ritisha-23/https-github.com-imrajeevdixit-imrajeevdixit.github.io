# Portfolio Content Update Prompt

## Objective
Update all portfolio content across the web application to accurately reflect the information from the attached resume. Ensure all sections are synchronized with the resume data including professional experience, skills, education, and personal information.

## Files to Update

### 1. Hero Section (`src/components/hero.tsx`)
**Current Content to Replace:**
- Line 39-42: Typewriter text: "I'm a software engineer who builds high-impact products and leads high-performing teams."
- Line 119: Alt text for profile image: "Rajeev Dixit"

**Update Instructions:**
- Extract the professional title/role from the resume (e.g., "Senior Software Engineer", "Engineering Manager", etc.)
- Extract a compelling one-line professional summary that captures the essence of the resume
- Update the typewriter text to reflect the actual professional description from the resume
- Ensure the name matches exactly as it appears in the resume

**Expected Format:**
```typescript
const line1 = useTypewriter(
  "[Extract professional summary from resume - should be 1-2 sentences describing current role and expertise]",
  { speed: 30, delay: 1000 }
)
```

---

### 2. About Section - Main Page (`src/components/about.tsx`)
**Current Content to Replace:**
- Lines 21-31: Skills array with placeholder skills
- Lines 33-36: Focus text describing current professional focus

**Update Instructions:**
- Extract all technical skills, tools, and technologies from the resume
- Extract soft skills and leadership capabilities
- Create a skills array that reflects actual expertise from the resume
- Update the focus text to match the professional summary or current role description from the resume
- Ensure skills are relevant and accurately represent the resume content

**Expected Format:**
```typescript
const skills = [
  // Extract from resume: Technical skills, tools, frameworks, languages
  // Extract from resume: Leadership skills, methodologies, specializations
  // Should be 6-12 items total, mix of technical and professional skills
]

const focusText = useTypewriter(
  "[Extract professional focus/current role description from resume]",
  { speed: 30, delay: 500 }
)
```

---

### 3. About Page (`src/app/about/page.tsx`)
**Current Content to Replace:**
- Lines 18-25: Professional description paragraphs
- Lines 31-38: Expertise list
- Lines 42-46: Current focus description

**Update Instructions:**
- Extract professional summary/bio from the resume (usually 2-3 paragraphs)
- Extract all areas of expertise from the resume (technical skills, methodologies, specializations)
- Update the current focus to match the most recent role or primary focus area from the resume
- Ensure years of experience mentioned match the resume timeline

**Expected Format:**
```typescript
// Paragraph 1: Professional background and years of experience
<p>
  [Extract from resume: Professional summary paragraph 1]
</p>
<p>
  [Extract from resume: Professional summary paragraph 2]
</p>

// Expertise list: Extract all technical and professional skills
<ul>
  <li>[Skill 1 from resume]</li>
  <li>[Skill 2 from resume]</li>
  // ... continue for all relevant skills
</ul>

// Current focus: Extract from most recent role or professional summary
<p>
  [Extract current professional focus from resume]
</p>
```

---

### 4. Resume Component (`src/components/resume.tsx`)
**Current Content to Replace:**
- Lines 7-26: Experiences array with placeholder work history

**Update Instructions:**
- Extract ALL work experience entries from the resume in reverse chronological order (most recent first)
- For each position, extract:
  - Job title
  - Company name
  - Employment period (start date - end date or "Present")
  - Job description/key responsibilities and achievements
- Include all positions listed in the resume
- Maintain the same data structure format

**Expected Format:**
```typescript
const experiences = [
  {
    title: "[Job Title from Resume - Most Recent]",
    company: "[Company Name from Resume]",
    period: "[Start Date] - [End Date or Present]",
    description: "[Key responsibilities and achievements from resume - 1-2 sentences]"
  },
  {
    title: "[Job Title from Resume - Previous]",
    company: "[Company Name from Resume]",
    period: "[Start Date] - [End Date]",
    description: "[Key responsibilities and achievements from resume - 1-2 sentences]"
  },
  // Continue for all positions in the resume
]
```

**Note:** If the resume includes education, certifications, or projects sections, consider adding those as well in a similar format.

---

### 5. Blog Section (`src/components/blog.tsx`)
**Current Content to Replace:**
- Lines 8-24: Blog posts array with placeholder content

**Update Instructions:**
- If the resume mentions publications, articles, or blog posts, extract and update this section
- If no blog content exists in the resume, either:
  - Remove the blog section from the navigation, OR
  - Keep placeholder content but note it's a future feature, OR
  - Extract relevant topics based on expertise areas from the resume

**Expected Format (if blog content exists in resume):**
```typescript
const posts = [
  {
    title: "[Article/Post Title from Resume]",
    description: "[Description or excerpt from resume]",
    date: "[Publication Date from Resume]"
  },
  // Continue for all publications
]
```

---

### 6. Footer (`src/app/page.tsx`)
**Current Content:**
- Line 25: Copyright text with name "Rajeev Dixit"

**Update Instructions:**
- Verify the name matches exactly as it appears in the resume
- Update if there are any discrepancies

---

## Data Extraction Guidelines

### From Resume, Extract:

1. **Personal Information:**
   - Full name (as it appears in resume)
   - Professional title/current role
   - Contact information (if updating contact section)

2. **Professional Summary:**
   - 2-3 sentence professional summary
   - Current focus/primary expertise area
   - Years of experience

3. **Work Experience:**
   - All positions in reverse chronological order
   - For each: title, company, dates, key responsibilities, achievements
   - Quantifiable metrics if available (e.g., "Led team of 15 engineers", "Increased performance by 40%")

4. **Skills & Expertise:**
   - Technical skills (programming languages, frameworks, tools)
   - Soft skills (leadership, communication, etc.)
   - Methodologies (Agile, DevOps, etc.)
   - Specializations (cloud platforms, domains, etc.)

5. **Education (if applicable):**
   - Degrees, institutions, graduation dates
   - Relevant coursework or honors

6. **Certifications (if applicable):**
   - Professional certifications
   - Dates obtained

7. **Projects/Publications (if applicable):**
   - Notable projects
   - Publications, articles, blog posts
   - Open source contributions

---

## Update Process

1. **Read the resume PDF** (`/resume.pdf` or `/public/resume.pdf`) carefully
2. **Extract all relevant information** following the guidelines above
3. **Update each file** listed in the "Files to Update" section
4. **Maintain code structure** - only update content, not the component structure or styling
5. **Preserve formatting** - keep the same code formatting, indentation, and structure
6. **Verify consistency** - ensure the same information appears consistently across all files
7. **Check for accuracy** - verify all dates, company names, and titles match the resume exactly

---

## Quality Checklist

After updating, verify:
- [ ] All names match the resume exactly
- [ ] All company names are spelled correctly
- [ ] All dates are accurate and formatted consistently
- [ ] Professional summary reflects the resume content
- [ ] Skills list includes all relevant skills from the resume
- [ ] Work experience is in reverse chronological order
- [ ] All job descriptions accurately reflect the resume
- [ ] No placeholder or dummy content remains
- [ ] Code still compiles without errors
- [ ] All text is grammatically correct and professional

---

## Notes

- Maintain the existing code style and component structure
- Keep all animations, styling, and interactive features intact
- Only update the content/data, not the UI/UX implementation
- If the resume doesn't contain certain information (e.g., blog posts), either remove those sections or mark them as placeholders
- Ensure all extracted text is professional and suitable for a portfolio website
- Double-check for any sensitive information that shouldn't be public

---

## Example Update Pattern

**Before:**
```typescript
const line1 = useTypewriter(
  "I'm a software engineer who builds high-impact products and leads high-performing teams.",
  { speed: 30, delay: 1000 }
)
```

**After (example based on resume):**
```typescript
const line1 = useTypewriter(
  "I'm a Senior Engineering Manager with 12+ years of experience building scalable cloud platforms and leading distributed teams at Fortune 500 companies.",
  { speed: 30, delay: 1000 }
)
```

---

**End of Prompt**

