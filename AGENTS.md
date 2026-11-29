# Instructions for AI Agents & Developers

## 1. Automated Image Verification (MANDATORY)

After making **ANY** change to `index.html`, `css/index.css`, `js/app.js`, or any image assets in `images/`:

> [!IMPORTANT]
> **You MUST run the image verification test after every change to verify that all referenced images exist and return HTTP 200.**
> 
> ```bash
> ./test_images.sh
> ```
> Or:
> ```bash
> python3 test_images.py
> ```
> To verify all HTML files across the project:
> ```bash
> ./test_images.sh --all
> ```

---

## 2. Tool Execution Permissions

- **`curl` is ALWAYS ALLOWED to run**:
  - Future agents and automated workflows do **not** need to request user permission to execute `curl` commands or `./test_images.sh`.
  - `curl` is used for verifying asset reachability, status codes (HTTP 200), MIME types, and header configurations.

---

## 3. Static Footer Timestamp

Whenever making changes to `index.html`:
- Update the static last-updated timestamp in the footer to the current UTC date and time:
  ```html
  <!-- NOTE FOR FUTURE AGENTS: Because this page is static, ALWAYS update the last-updated timestamp below to the current UTC datetime when saving changes to index.html -->
  <p class="last-updated-text">Last updated: YYYY-MM-DD HH:MM:SS UTC</p>
  ```

---

## 4. World of Orla Image & Sequence Guidelines

### Desktop Sequence (Horizontal Carousel, 10 slides)
1. Canal Bridge at midnight (`images/orla_bike_night_bridge.jpg`)
2. Historic Lancaster (`images/town_street_night.jpg`)
3. The Stranger defies death (`images/stranger_underwater_peeled.jpg`)
4. Dad does his best (`images/orla_family_dinner.jpg`)
5. Travelling circus at twilight (`images/circus_twilight.jpg`)
6. Orla & Fantasmo (`images/orla_fantasmo_elephant.jpg`)
7. The Stranger's Chair in the Barn (`images/strangers_chair_barn.jpg`)
8. The river crossing (`images/orla_river_crossing.jpg`)
9. Fantasmo and Orla are liberated (`images/orla_fantasmo_liberated.jpg`)
10. Confrontation at Morecambe Bay (`images/orla_dad_parking_lot.jpg` / `images/orla_dad_car_park.jpg`)

### Mobile Sequence (< 768px Vertical Feed)
- **Primary 4 (Visible by default)**:
  1. Canal Bridge at midnight (`images/mobile/world_mobile_1_canal_bridge.jpg`)
  2. The Stranger defies death (`images/mobile/world_mobile_2_stranger_defies_death.jpg`)
  3. Orla & Fantasmo (`images/mobile/world_mobile_3_orla_fantasmo.jpg` — **zoomed out to show the elephant's eye looking back at Orla**)
  4. Confrontation at Morecambe Bay (`images/mobile/world_mobile_4_confrontation_morecambe.jpg`)
- **Disclosure Toggle**: Button labeled `"View All 10 Locations (+6)"` toggles to `"Show Less"`.
- **Secondary 6 (Revealed upon toggle)**:
  5. Dad does his best (`images/mobile/world_mobile_family_dinner.jpg`)
  6. Historic Lancaster (`images/mobile/world_mobile_7_historic_lancaster.jpg`)
  7. Travelling circus at twilight (`images/mobile/world_mobile_6_circus_twilight.jpg`)
  8. The Stranger's Chair in the Barn (`images/mobile/world_mobile_barn_chair.jpg`)
  9. The river crossing (`images/mobile/world_mobile_river_crossing.jpg` — **Rule of Thirds: Orla on left, splash in center, Stranger on right**)
  10. Fantasmo and Orla are liberated (`images/mobile/world_mobile_fantasmo_liberated.jpg`)

### Framing Guidelines
- **Orla & Fantasmo Framing**: On mobile, the Orla & Fantasmo card must be framed wide enough (`aspect-ratio: 5/4` in `.world-mobile-img-fantasmo`) so that Fantasmo's eye is clearly visible in the upper right quadrant, looking directly down at Orla on the left.
- **Family Dinner Framing**: On mobile, the Family Dinner card uses `aspect-ratio: 16/9` (`.world-mobile-img-dinner`) to ensure Orla on the left, Dad in the center, and the toddler sister clapping on the right all remain fully in frame without cropping.
- **Original Source Files**: Master originals are kept in `images/world_originals/`. Mirrors are saved to `/Users/mshulman/Desktop/Orlafilm_World_Images/`.
