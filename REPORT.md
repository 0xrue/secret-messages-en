# Technical Report: Classical Cipher Trainer — CBC Mode, Hill Cipher, and Defect Review

| | |
|---|---|
| **Deliverable** | `index.html` (single-file web application) |
| **Baseline** | `encryption 1.html` (Playfair-only trainer) |
| **Date** | December 8, 2026 |
| **Status** | Complete; all automated checks passed |

## 1. Executive Summary

The application was extended in two stages and reviewed for defects, with particular attention to the interactive tutorial.

- **CBC mode** was added with IV support, step-by-step visualization, and practice missions.
- **Hill cipher** (2×2 key matrix over Z₂₆) was added as a second cipher. It works in both the plain and CBC modes and has its own tutorial text, matrix view, key validation, and missions.
- **Mode naming:** the plain mode is labelled with the cipher's own name ("Playfair" or "Hill"). The term "ECB" no longer appears anywhere in the interface.
- **Core cipher was correct.** The baseline's Playfair implementation reproduces the standard reference vector exactly. The defects found were in tutorial content and user interface, not in the cryptographic logic.
- **Ten defects were corrected**, most of them in the tutorial and in feedback to the user.
- **Verification:** known test vectors for both ciphers, 10,000 randomized round trips, an exhaustive bijection check for Playfair, an exhaustive key-space check for Hill, and 92 UI checks all passed.

## 2. CBC Mode Design

### 2.1 Construction

With IV = C₀ and `F` the cipher's block transform (Playfair digraph transform, or multiplication by the Hill key matrix):

- **Encrypt:** `Cᵢ = F(Pᵢ ⊞ Cᵢ₋₁)`
- **Decrypt:** `Pᵢ = F⁻¹(Cᵢ) ⊟ Cᵢ₋₁`

where `⊞` / `⊟` are letter-wise addition and subtraction. Playfair uses the 25-letter alphabet (A=0 … Z=24, J merged with I) modulo 25. Hill uses the full alphabet (A=0 … Z=25) modulo 26.

### 2.2 Handling of identical-letter pairs (Playfair only)

Playfair cannot encrypt a digraph whose two letters are identical. In the plain mode this is avoided by inserting a filler letter, but in CBC the mixing step can *produce* such a pair after plaintext has already been split. Inserting filler at that point would break invertibility.

The implementation therefore defines an extension rule: an identical-letter pair has each letter advanced one cell in the key square (reversed on decryption). Standard Playfair maps distinct pairs to distinct pairs and the extension maps identical pairs to identical pairs, so the combined transform is a bijection over all 625 digraphs. This was verified exhaustively (Section 5). Hill has no such restriction, so it needs no special rule.

In CBC mode no filler is inserted between repeated letters; a single trailing `X` is added only when the message length is odd.

### 2.3 Effect on pattern leakage

For the input `ATTACK ATTACK ATTACK`, IV `QZ`:

| Cipher | Mode | Distinct ciphertext digraphs |
|---|---|---|
| Playfair (key `MONARCHY`) | Plain | 3 of 9 (pattern visible) |
| Playfair | CBC | 9 of 9 |
| Hill (key `HILL`) | Plain | 3 of 9 (pattern visible) |
| Hill | CBC | 9 of 9 |

## 3. Hill Cipher Implementation

### 3.1 Method

- The 4-letter key is read row-wise into a 2×2 matrix `K` (A=0 … Z=25). Example: `DDCF` → `[3 3; 2 5]`.
- `K` must be invertible modulo 26, i.e. `det(K) = ad − bc` must be coprime to 26. The inverse is `K⁻¹ = det⁻¹ · adj(K) (mod 26)`.
- Messages are split into letter pairs (a trailing `X` is added to odd-length input) and treated as column vectors. Encryption is `C = K·P (mod 26)`; decryption is `P = K⁻¹·C (mod 26)`.
- J is an ordinary letter (no merging with I).

### 3.2 User-facing behavior

- Cipher selector; each cipher remembers its own key when switching.
- Live key feedback: the matrix and its determinant are shown while typing, marked valid or invalid. Encryption with an invalid key is blocked with a message stating the determinant.
- The random-key button always produces an invertible key.
- Step viewer shows the modular arithmetic for each pair, including the intermediate unreduced values and, in CBC, the chaining step.
- The visualization panel shows `K` and `K⁻¹` (the one in use is highlighted) and a letter-to-number table.
- Tutorial text switches to Hill-specific steps.
- Two Hill missions were added (one in CBC).

## 4. Defects Found and Corrected

The baseline cipher logic required no changes. All items below are tutorial, usability, or feedback defects.

| # | Area | Defect | Impact | Resolution |
|---|---|---|---|---|
| 1 | Tutorial | No written explanation of the rules; digraph splitting and filler insertion were invisible, so users could not tell why `MEET` became `ME ET`. | High | Added an explanatory section covering each cipher's rules and CBC. Added a line showing the digraphs and the number of filler letters. |
| 2 | Tutorial | Rectangle rule text was incomplete ("takes the column of the other"). | Low | Corrected wording. |
| 3 | Tutorial | Key square did not show which cells come from the keyword. | Medium | Keyword cells are underlined; a legend explains the highlights. |
| 4 | Tutorial | Step display height was too small, causing layout shifts while stepping. | Low | Increased and fixed the minimum height. |
| 5 | Tutorial | Play button did nothing, silently, when no steps existed. | Medium | Now prompts the user to encrypt or decrypt first. |
| 6 | Feedback | Copy button reported success when there was nothing to copy. | Medium | Now reports that there is nothing to copy. |
| 7 | Feedback | Mission "Confirm" with an empty answer reported "wrong". | Low | Now asks for an answer. |
| 8 | Feedback | Success messages used the same red as errors. | Low | Success is now green. |
| 9 | Feedback | Input warnings were handled as errors and could not combine; an empty keyword was silently accepted. | Medium | Warnings are combined, and an empty Playfair keyword now produces a notice. |
| 10 | Feedback | After decryption, trailing filler `X` was unexplained. | Low | A hint is shown when the output contains `X`. |

## 5. Verification

| Check | Method | Result |
|---|---|---|
| Playfair reference vector | "Hide the gold in the tree stump", key "Playfair example" | Match (baseline and new) |
| Hill reference vector | Key `DDCF`, plaintext `HELP` → `HIAT`, and back | Match |
| Round trips | 5,000 random key/message/IV combinations per cipher, alternating plain and CBC | 10,000 / 10,000 |
| Playfair bijection | All 625 digraphs, encrypt then decrypt | 625 / 625 |
| Hill key space | All 26⁴ = 456,976 keys: count of invertible keys, and `K·K⁻¹ = I` for each | 157,248 invertible (matches the theoretical count); 0 incorrect inverses |
| Hill key validation | Singular and short keys rejected; 50 random keys all valid | Pass |
| Missions | All 8 missions, encrypt then decrypt | Pass |
| UI behavior | 92 scripted checks: encrypt, decrypt, swap, mode and cipher switching, key restore, IV validation, play/pause, demo, matrix highlighting, missions, stale-state reset, absence of the word "ECB" | 92 / 92, no script errors |

During earlier testing, one expected value in a UI check was wrong (it overlooked the trailing `X` appended to a 19-letter message). The check was corrected; the application was not at fault.

## 6. Limitations

- **Browser coverage.** UI checks ran in a simulated DOM (jsdom), not a real browser. Visual layout, particularly on mobile, has not been verified.
- **CBC is a teaching extension.** It is not a standardized construction for these ciphers, and the identical-pair rule is specific to this tool.
- **Cryptographic strength.** Playfair and Hill are classical ciphers that are straightforward to break. Hill is linear, so a small amount of known plaintext reveals the key. CBC chaining does not change this. Neither should be used to protect real data.
- **Hill scope.** Only 2×2 keys are supported.
- **Alphabet.** In Playfair, J is merged with I, so decryption may return I where J was intended. Non-English letters, digits, and symbols are discarded in both ciphers.

## 7. Suggested Next Steps

1. Run a visual check in Chrome and Safari at phone width.
2. Optionally add 3×3 Hill keys.
3. Optionally add a "reveal answer" option for missions.

## 8. Update: Arabic / English Interface

`encryption-ciphers.html` was renamed to `index.html` for GitHub Pages, and a language switch was added. Arabic is the default; the choice is saved in the browser. Cipher logic is unchanged.

Checked in headless Chromium at 375 px width: both ciphers in both modes, switching language in both directions, saved preference after reload, no script errors and no horizontal scrolling. The only Arabic left in English mode is the switch button. This covers part of the browser-coverage limitation in Section 6; Safari and real devices are still untested. The checks in Section 5 were run on the previous version and the 92 UI checks were not re-run.
