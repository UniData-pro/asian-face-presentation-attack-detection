# Asian Face Presentation Attack Detection Dataset: 12,408 Videos of 12 People
A face liveness detection dataset of **12,408 videos** of **12 Asian people** (7 women, 5 men, ages 20–62). Each person is recorded **without attacks (genuine sessions)** and in up to **16 presentation attack scenarios**: 2D printed masks, silicone masks, and replay of the person's video on a phone, tablet, monitor or laptop. Built for training and testing **face anti-spoofing (PAD)** models against **iBeta Level 2** requirements (ISO/IEC 30107-3).

**[Get the full dataset](https://unidata.pro/datasets/asian-face-presentation-attack-detection/?utm_source=github&utm_medium=referral&utm_campaign=asian-face-presentation-attack-detection)**

## Example

![asian-pad-example-244S](https://cdn-uploads.huggingface.co/production/uploads/66b9a1accb3c168701cb4c5a/Zr0Wz87XnLeayCxMGzImO.jpeg)

One person from the preview: a video without attacks and 16 attack scenarios.

## Dataset at a Glance

| Characteristic | Data |
|---|---|
| Videos | 12,408 (MP4, MOV) |
| People | 12 |
| Videos per person | 938–1,216 (mean 1,034) |
| Scenarios per person | 14–17 (no attack + up to 16 attacks) |
| Gender | 7 women, 5 men |
| Age | 20–62 (median 29) |
| Ethnicity | Asian |
| Capture devices | 4 smartphones: Samsung Galaxy A53, iPhone 14, Xiaomi Redmi Note 12 Pro+, OPPO A18 |
| Replay devices | 11 phones, tablets, laptops and monitors |
| Recording conditions | 9 backgrounds, 6 camera positions, 2 shooting distances; wigs, glasses, beards, scarves, hoods, hats |
| Collection | Recorded by the Unidata team in a rented studio |

## Attack Scenarios

| Group | Scenarios | Share of videos |
|---|---|---|
| Genuine (no attack) | 1 | 20.3% |
| 2D masks | 10: on a table, wrapped around a cylinder, on a stand, worn by a person with or without eye cutouts, with printed attributes, with voluminous face parts; some recorded on a second device | 46.4% |
| Replay attacks | 4: phone, tablet, monitor, laptop | 30.1% |
| Silicone masks | 2: main and second device (recorded with 2 of the 12 people) | 3.2% |

## Statistics

![asian-pad-statistics](https://cdn-uploads.huggingface.co/production/uploads/66b9a1accb3c168701cb4c5a/ZWejpxggTuwrI-gxI3i0-.png)

## Metadata

| Field | Description |
|---|---|
| id_person | Person ID. Person-level fields (gender, age, ethnos) are the same in all videos of one person |
| gender | Gender: female, male |
| age | Age in years |
| ethnos | Ethnicity: Asian |
| attack_number | Scenario code: 1 = genuine (no attack), 2.2–12.1 = attack scenarios |
| attack_name | Scenario description |
| video | Video number; matches the last part of the file name |
| background | Background behind the person or mask (9 values: fabrics, photo backgrounds, brick wall, wallpaper); N/A for replay on a monitor or laptop |
| camera_position | Straight, At eye level, Above, From below, On the left, On the right |
| view | Shooting distance: Close, Very close |
| paper | Paper of the printed mask: Matte, Glossy; N/A for other scenarios |
| attributes | Wig, Glasses, Beard, Scarf, Hood, Hat with the item number, joined with "+"; "Without attributes" if none |
| light | Lighting color in selected 2D mask scenarios: Cold, Warm; N/A otherwise |
| capture_device | Smartphone that recorded the video |
| demo_device | Screen that showed the replayed video; N/A for non-replay scenarios |

## Preview Structure

The preview contains 32 videos of 2 people: all 17 scenarios for person 244S and 15 scenarios for person 76 (no silicone mask).

- `244S/`, `76/` — videos of one person each
- File name: `{scenario}__{person}_{video}`, e.g. `8_2__244S_1063.mov` — scenario 8.2 (silicone mask), person 244S, video 1063
- `asian_pad_sample_metadata.csv` — metadata, one row per video

## Use Cases

- Liveness detection and face anti-spoofing for eKYC and remote onboarding
- Pre-certification testing of PAD algorithms for iBeta Level 2 / ISO/IEC 30107-3 (APCER, BPCER). The dataset alone does not establish certification
- Detection of 2D mask, silicone mask and replay attacks
- Robustness checks across smartphones, backgrounds, camera angles and wearable attributes

## 💵 Buy the Dataset

This is a limited preview of the data. To access the full dataset, [contact us](https://unidata.pro/datasets/asian-face-presentation-attack-detection/?utm_source=github&utm_medium=referral&utm_campaign=asian-face-presentation-attack-detection) to discuss your requirements and pricing.

## Similar Datasets

- [iBeta Level 1 Dataset](https://unidata.pro/datasets/ibeta-level-1-video-attacks/?utm_source=github&utm_medium=referral&utm_campaign=asian-face-presentation-attack-detection)
- [iBeta Level 2 Dataset](https://unidata.pro/datasets/ibeta-level-2-video-attacks/?utm_source=github&utm_medium=referral&utm_campaign=asian-face-presentation-attack-detection)
- [Anti-Spoofing Real Videos Dataset](https://unidata.pro/datasets/face-anti-spoofing/?utm_source=github&utm_medium=referral&utm_campaign=asian-face-presentation-attack-detection)
- [Synthetic Passports Dataset](https://unidata.pro/datasets/synthetic-passports/?utm_source=github&utm_medium=referral&utm_campaign=asian-face-presentation-attack-detection)
- [African Face Presentation Attack Detection Dataset](https://unidata.pro/datasets/african-face-presentation-attack-detection/?utm_source=github&utm_medium=referral&utm_campaign=asian-face-presentation-attack-detection)
- [Latino Face Presentation Attack Detection Dataset](https://unidata.pro/datasets/latino-face-presentation-attack-detection/?utm_source=github&utm_medium=referral&utm_campaign=asian-face-presentation-attack-detection)

## 🌐 [UniData](https://unidata.pro/datasets/asian-face-presentation-attack-detection/?utm_source=github&utm_medium=referral&utm_campaign=asian-face-presentation-attack-detection) provides high-quality datasets, content moderation, data collection and annotation for your AI/ML projects
