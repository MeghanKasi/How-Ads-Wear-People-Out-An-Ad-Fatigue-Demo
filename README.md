How Ads Wear People Out: An Ad Fatigue Demo
An interactive, single-page concept demo showing how digital advertising can wear viewers down. Scroll a simulated social feed, turn up the ads, and watch how the viewer's mood and attention change.
Note: This is a concept demo. The scoring, mood faces, brand names and pop-up offers are simplified or invented for illustration. They are not research results.
About
This demo accompanies my MSc dissertation topic on digital advertising fatigue and consumer avoidance. It turns three well-known ideas from psychology and advertising research into something you can play with, so the concepts are easy to grasp before the real survey data is collected.
What it does
Three sliders control the simulated feed:
Control	What it changes
How often ads appear	Number of ads mixed into the feed (1 to 6)
How pushy they are	Visual intensity of the ads, from subtle labels to loud banners
How cluttered the screen is	Pop-ups, offers and cookie banners piled over the feed
As you move the sliders, the demo updates:
A phone-style live feed that re-renders with more or fewer ads and pop-ups
A mood face for the viewer, from calm to completely worn out
Three five-level meters, each linked to a theory:
Feeling pushed (Psychological Reactance)
Mental overload (Cognitive Load)
Avoiding the ads (Ad avoidance, Cho & Cheon, 2004)
At higher avoidance levels the ads visibly fade in the feed, mimicking banner blindness.
Theoretical background
Psychological Reactance: Brehm, J. W. (1966). A theory of psychological reactance. Academic Press.
Cognitive Load: Sweller, J. (1988). Cognitive load during problem solving: Effects on learning. Cognitive Science, 12(2), 257–285.
Ad avoidance online: Cho, C.-H., & Cheon, H. J. (2004). Why do people avoid advertising on the Internet? Journal of Advertising, 33(4), 89–97.
These sources inspire the ideas only. The demo does not reproduce their findings.
Getting started
No build step or dependencies. It is one self-contained HTML file.
bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
open ad_fatigue_demo_1.html   # or just double-click the file
You can also host it with GitHub Pages: go to Settings → Pages, choose your branch, and open the published link.
Features
Vanilla HTML, CSS and JavaScript, no frameworks
Responsive layout that works on desktop and mobile
Light and dark themes (follows system setting, with a manual toggle)
Accessible controls: labelled sliders, keyboard focus styles, and live-region updates for the results panel
Uses Google Fonts (Sora and DM Sans) with system font fallbacks
Project structure
.
├── ad_fatigue_demo_1.html   # the entire demo
└── README.md
Limitations
Scores come from a simple weighted formula, not from empirical data
Brand names, ads and posts are fictional
Real findings will be added after data collection for the dissertation is complete
License
Add a license of your choice (for example MIT) before publishing.
Author
MSc dissertation project on digital advertising fatigue and consumer avoidance.
