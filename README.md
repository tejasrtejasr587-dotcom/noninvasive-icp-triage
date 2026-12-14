# noninvasive-icp-triage
Research scoping for non-invasive ICP triage from clinical fundus/OCT data labeled for papilledema, Frisén grade, or LP opening pressure, benchmarked against ONSD ultrasound. OSD-817 ex vivo histology serves only as a mechanistic reference. Not a diagnostic tool.

**The work is a study of whether eye images can flag raised intracranial pressure (ICP) without a lumbar puncture, and AI detection of papilledema on its own isn't new.**

**Summary**
- **Problem:** measuring LP opening pressure is invasive. Papilledema (optic disc swelling from raised ICP) is visible on eye imaging.
- **Goal:** a triage model using fundus/OCT images with confirmed labels (papilledema, Frisén grade or opening pressure).
- **Test:** sensitivity and specificity for your model and ONSD ultrasound on the same patients, against the same reference standard.
- **Excluded:** Kermany OCT, whose macular labels don't measure ICP or disc edema.
- **Mechanistic reference only:** OSD-817 comes from a study of spaceflight-associated neuro-ocular syndrome (SANS) in an ex vivo human eye model.

**Why work on it** (my inference; you haven't stated your motivation)
- Screening could help decide who needs urgent referral or LP.
- The same pressure question matters for astronaut eye health.

**Uniqueness**
- **Not new:** deep learning has already been used to grade papilledema severity from fundus photographs and to separate it from optic disc drusen.
- **Possible gap:** a paired comparison of image AI and ONSD ultrasound against LP pressure. My quick search didn't surface one, which doesn't show that none exists.
- **Safe claim:** "a rigorously benchmarked triage evaluation", not "first" or "novel".

**Correct before publishing**
- **"Non-perfused":** the model uses flow to maintain ICP and IOP chamber pressures. If you mean no blood perfusion, write "no vascular perfusion".
- **"Without intact optic nerve sheaths":** I couldn't verify this. The paper describes a chamber design that isolates the posterior segment's surroundings from its optic nerve, so check the methods section.

**Main feasibility risk:** you need clinical images paired with LP pressure and ONSD readings. I haven't identified a public dataset with all three, so you'll likely need a hospital collaborator and ethics approval.

Sources:
- [TAS SANS study (npj Microgravity)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9616431/)
- [NASA OSDR listing](https://osdr.nasa.gov/bio/repo/search?q=&data_source=alsda&data_type=study)
- [Papilledema severity grading study](https://www.semanticscholar.org/paper/Accuracy-of-a-Deep-Learning-System-for-of-Severity-Vasseneix-Najjar/87b5aaeada976fde83fd9d39ddd3dcf1cb016715)
- [Drusen vs papilledema study](https://www.medrxiv.org/content/10.1101/2023.05.24.23290447v1)
