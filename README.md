# Laboratory R1 Test Your Blur

An interactive web-based questionnaire for testing knowledge of ionising radiation safety, Singapore radiation legislation, licensing, and precautions.

## Features

- **150 Multiple-Choice Questions** covering:
  - 100 questions on ionising radiation fundamentals from course notes (types, activity, dose, biological effects, monitoring, transport, accidents, regulations)
  - 20 additional general radiation theory questions (advanced physics concepts, interactions, therapeutic applications)
  - 30 Singapore-specific radiation legislation, licensing, protection standards, and regulatory compliance (IR1-IR5, R1 registration, RPNSG, regulations 2023, medical examinations, QP requirements)
- **Interactive Quiz Interface** with real-time progress tracking
- **Random Question Selection** - 70 questions are randomly selected from the pool of 150 for each quiz attempt
- **Instant Scoring** with detailed answer review
- **Responsive Design** works on desktop and mobile devices
- **No Backend Required** - fully client-side (works offline)

## Content Coverage

### General Ionising Radiation Topics
- Types and properties of ionising radiation (alpha, beta, gamma, x-rays)
- Activity, half-life, and decay calculations
- Biological effects (somatic and genetic)
- Dose limits and ALARA principle
- External and internal radiation protection
- Radiation detection and monitoring instruments
- Transport of radioactive materials
- Emergency procedures

### Singapore-Specific Topics
- Radiation Protection Act and regulations
- Licensing system (IR1, IR2, IR3, etc.)
- National Environment Agency (NEA) authority
- Radiation worker registration requirements
- Occupational exposure limits per RP(IR)R 2023
- Disposal and handling regulations

## How to Use

1. Open `index.html` in any modern web browser
2. Answer all 70 questions (questions are randomized in presentation)
3. Click "Submit Quiz" to see your score and review answers
4. Score breakdown shows:
   - Total score (X/70)
   - Percentage score
   - Feedback based on performance
   - Detailed review of each answer

## Hosting on GitHub Pages

### Setup Instructions

1. **Create a GitHub repository**:
   - Go to [github.com/new](https://github.com/new)
   - Name it: `<your-username>.github.io` (for personal site) or any name for project site
   - Set it to Public
   - Click "Create repository"

2. **Initialize local repository**:
   ```bash
   cd radiation_exam
   git init
   git add .
   git commit -m "Initial commit: Laboratory R1 Test Your Blur questionnaire"
   ```

3. **Connect to GitHub**:
   ```bash
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repository-name>.git
   git push -u origin main
   ```

4. **Enable GitHub Pages** (if using project site):
   - Go to repository Settings → Pages
   - Set Branch: `main`, Folder: `/ (root)`
   - Click Save

5. **Access your quiz**:
   - Personal site: `https://<your-username>.github.io`
   - Project site: `https://<your-username>.github.io/<repository-name>`

## Browser Compatibility

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## File Structure

```
radiation_exam/
├── index.html      # Complete quiz application
├── README.md       # This file
└── .gitignore      # Git configuration (optional)
```

## Technical Details

- **Pure HTML5/CSS3/JavaScript** - No framework dependencies
- **Self-contained** - All code in single HTML file
- **Local storage ready** - Can be enhanced with browser localStorage for progress saving
- **Accessible** - Semantic HTML, keyboard navigation support

## Future Enhancements

- Progress saving between sessions
- Category-based filtering
- Timed quiz mode
- Randomized question order
- Export results as PDF
- Statistics tracking
- Mobile app version

## License

Educational material for radiation safety training. Ensure content accuracy for official certification purposes.

## References

Based on:
- Singapore Radiation Protection (Ionising Radiation) Regulations 2023
- ICRP (International Commission on Radiological Protection) 2007 Recommendations
- IAEA (International Atomic Energy Agency) International Basic Safety Standards
