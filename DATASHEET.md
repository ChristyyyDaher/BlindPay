# BlindPay dataset datasheet

## Composition and provenance

This package contains 1,113 photographs used in the frozen experiment. The source had 1,206 files: 1,113 photos and 93 empty `.gitkeep` placeholders. The placeholders were removed; no manifest photos were removed.

The project describes these as team-collected Lebanese and US banknote photographs, plus no-banknote scenes. Capture devices, dates, individual collectors, and owner/participant permissions have not been independently documented. This datasheet records the available evidence and does not certify those details.

## Labels and counts

| Class | Photos | Groups | Train | Validation | Test |
| --- | ---: | ---: | ---: | ---: | ---: |
| LBP_10000 | 90 | 9 | 50 | 20 | 20 |
| LBP_100000 | 92 | 9 | 50 | 21 | 21 |
| LBP_20000 | 90 | 9 | 50 | 20 | 20 |
| LBP_5000 | 92 | 9 | 51 | 20 | 21 |
| LBP_50000 | 90 | 9 | 50 | 20 | 20 |
| NO_BANKNOTE | 90 | 9 | 50 | 20 | 20 |
| USD_1 | 90 | 9 | 50 | 20 | 20 |
| USD_10 | 91 | 9 | 50 | 21 | 20 |
| USD_100 | 90 | 9 | 50 | 20 | 20 |
| USD_20 | 90 | 9 | 50 | 20 | 20 |
| USD_5 | 90 | 9 | 50 | 20 | 20 |
| USD_50 | 118 | 12 | 78 | 20 | 20 |

Totals: **1,113 photos; 111 group identifiers; 629 train, 242 validation, 242 test**. Nine groups are NO_BANKNOTE scenes; the other 102 are labelled banknote groups. Group names represent intended physical-note identity, which was not independently verified.

| Split | Clean | Difficult | Groups |
| --- | ---: | ---: | ---: |
| train | 309 | 320 | 63 |
| val | 120 | 122 | 24 |
| test | 122 | 120 | 24 |

There are 551 clean and 562 difficult photos. Test subsets contain 122 clean and 120 difficult images. The clean/difficult labels are collection metadata, not a measured severity score. Both banknote faces occur in inspected examples, but the manifest does not record face/side, so exhaustive front/back coverage is not certified.

## Organization and processing

Paths follow `data/raw/CLASS/GROUP/CONDITION/photo`. Class, group, and condition come from those paths. `data/manifest.csv` is the exact manifest copied from the completed training results. The split seed is 0; groups stay entirely within one split. Group-disjoint splitting prevents declared-group overlap but cannot prove that collectors never photographed the same physical note under different IDs.

The loader corrects EXIF orientation, converts to RGB, resizes to 224 x 224, and converts HWC uint8 into CHW float32 in [0,1]. Training-only augmentation applies fold masking, blur, brightness/contrast, noise, orientation, and crop effects independently with probability 0.4. Validation and test images receive no random augmentation. Cached originals remain separate from randomly transformed samples.

## Access, consent, and privacy

Photos are supplied locally for this private project; no open-data licence or permission record was provided. Some inspected examples contain people, partial faces, hands, and indoor surroundings. The earlier planned statement that photos contain no people is not supported by inspection. Ownership, participant consent, and permission to redistribute remain **unconfirmed**. Packaging locally is not evidence of publication permission.

## Limitations

Only 12 labels are covered. Groups and camera/background diversity are limited; real folds, lighting, blur, orientation, partial visibility, and surrounding objects affect recognition. The held-out test uses this collection rather than an independently collected deployment study. Additional untouched photos, new physical notes, and user studies are needed to assess generalization. No counterfeit detection, individual-note identity tracking, or currency conversion is implemented.

## Evidence

See the completed run under `results/` for the frozen manifest, inventory (including excluded placeholder paths), split figures, error records, and measured results. `manual_visual_review.json` documents visual observations of ten recorded misclassifications; causes are hypotheses rather than causal evidence.
