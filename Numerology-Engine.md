# Numerology Engine

The Numerologist platform combines Åse Steinsland’s Scandinavian numerology method with modern Python architecture to provide accurate energetic profiles and AI-supported interpretations.  
All calculations in this engine are **based on Åse Steinsland’s mapping system** and are implemented by **Setaei Intelligence** with full credit to her original framework.

---

## Core Calculations

| Number | Description | Source | Implementation Highlights |
| --- | --- | --- | --- |
| **Life Path** | Main life lessons and direction. | Birth date digits | `_reduce_digits()` sums the digits from `YYYYMMDD` and repeatedly reduces the sum until a single digit or a master number (11, 22, 33) remains. |
| **Birth Day** | Innate gifts shown by day of birth. | Day portion of birth date | Uses the same reduction helper as Life Path. |
| **Expression** | Outward abilities and communication style. | Full birth name (letters only) | Each letter is mapped to a numeric value according to Åse Steinsland’s system (`LETTER_VALUES`). Values are summed and reduced to a single digit or preserved as a master number. |
| **Soul Urge** | Inner drives and emotional energy. | Vowels from full name | Applies `_reduce_name` with `filter_set=VOWELS`. |
| **Personality** | How others perceive the person. | Consonants from full name | Applies `_reduce_name` with consonants (`LETTER_VALUES - VOWELS`). |
| **Maturity** | Late-life synthesis of Life Path + Expression. | Combination of results | Adds the two values and reduces again via `_reduce_digits()`. |

All reduction functions respect master numbers — 11, 22, and 33 remain unbroken.

---

## Result Model

`NumerologyResult` stores and exposes the six main calculations through a simple `as_dict()` interface.

```python
@dataclass
class NumerologyResult:
    life_path: int
    expression: int
    soul_urge: int
    personality: int
    birth_day: int
    maturity: int

    def as_dict(self) -> Dict[str, int]:
        ...
