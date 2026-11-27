# CalcDigi Core Calculation Engines & Workload Algorithms

[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-blue.svg)](https://www.typescriptlang.org/)
[![Platform](https://img.shields.io/badge/Platform-CalcDigi.com-teal.svg)](https://www.calcdigi.com)
[![Tools](https://img.shields.io/badge/Calculators-330%2B-green.svg)](https://www.calcdigi.com)

Open-source core mathematical, academic, and financial calculation algorithms powering [CalcDigi](https://www.calcdigi.com), a modern suite of 330+ lightning-fast, ad-free web calculation tools.

Designed for students, engineers, developers, and educators who need lightweight, client-side formulas with zero dependencies and verified precision benchmarks.

---

## Live Interactive Tools

Every algorithm in this repository is available as a free, responsive web utility on the official platform:

* [CalcDigi Web Platform](https://www.calcdigi.com): Access the complete directory of 330+ online calculators.
* [College Study Hours Calculator](https://www.calcdigi.com/calculators/education/study-hours-calculator): Calculate weekly study workloads using the Carnegie 2:1 rule with 12, 15, and 18 credit hour matrices.
* [College GPA Calculator](https://www.calcdigi.com/calculators/education/gpa-calculator): Fast 4.0 scale semester and cumulative GPA planning with credit weighting.
* [Class Attendance Calculator](https://www.calcdigi.com/calculators/education/attendance-calculator): Plan attendance percentages, calculate minimum class requirements, and monitor 75% bunk rules.
* [Percentage Calculator with Formulas](https://www.calcdigi.com/calculators/math/percentage-calculator): Step-by-step percentage increase, percentage decrease, and fraction conversions.
* [Sales Tax by State Calculator](https://www.calcdigi.com/calculators/finance/sales-tax-calculator): Pre-tax and post-tax retail purchase calculations with local and state tax brackets.

---

## Included Algorithms & Usage

### 1. College Study Hours Calculator (Carnegie 2:1 Rule)

Calculates recommended weekly independent study hours based on semester credit load and academic course rigor:

```typescript
export interface StudyHoursInput {
  creditHours: number;
  rigorMultiplier?: number; // 2.0 = Standard, 2.5 = Intensive, 3.0 = STEM / Lab-heavy
}

export interface StudyHoursResult {
  inClassWeeklyHours: number;
  outsideWeeklyStudyHours: number;
  totalWeeklyCommitment: number;
  statusRecommendation: string;
}

export function calculateStudyHours(input: StudyHoursInput): StudyHoursResult {
  const { creditHours, rigorMultiplier = 2.0 } = input;
  const inClassWeeklyHours = creditHours;
  const outsideWeeklyStudyHours = creditHours * rigorMultiplier;
  const totalWeeklyCommitment = inClassWeeklyHours + outsideWeeklyHours;

  let statusRecommendation = 'Standard Academic Schedule';
  if (totalWeeklyCommitment >= 50) {
    statusRecommendation = 'Severe Academic Overload: Consider reducing credit units';
  } else if (creditHours >= 12) {
    statusRecommendation = 'Full-Time Student Status (Equivalent to a full-time job)';
  } else {
    statusRecommendation = 'Part-Time Student Schedule';
  }

  return {
    inClassWeeklyHours,
    outsideWeeklyStudyHours,
    totalWeeklyCommitment,
    statusRecommendation
  };
}
```

---

### 2. College Attendance & Minimum Requirement Calculator

Calculates whether a student meets mandatory attendance thresholds (e.g. 75% rule) and computes how many future lectures can be safely missed:

```typescript
export interface AttendanceInput {
  attendedClasses: number;
  totalClassesHeld: number;
  requiredPercentage?: number; // Standard is 75%
}

export interface AttendanceResult {
  currentPercentage: number;
  meetsRequirement: boolean;
  canBunkNextClasses: number;
  classesNeededToReachTarget: number;
}

export function calculateAttendance(input: AttendanceInput): AttendanceResult {
  const { attendedClasses, totalClassesHeld, requiredPercentage = 75 } = input;
  const currentPercentage = Number(((attendedClasses / totalClassesHeld) * 100).toFixed(2));
  const meetsRequirement = currentPercentage >= requiredPercentage;

  let canBunkNextClasses = 0;
  let classesNeededToReachTarget = 0;

  if (meetsRequirement) {
    canBunkNextClasses = Math.floor(
      (100 * attendedClasses - requiredPercentage * totalClassesHeld) / requiredPercentage
    );
  } else {
    classesNeededToReachTarget = Math.ceil(
      (requiredPercentage * totalClassesHeld - 100 * attendedClasses) / (100 - requiredPercentage)
    );
  }

  return {
    currentPercentage,
    meetsRequirement,
    canBunkNextClasses: Math.max(0, canBunkNextClasses),
    classesNeededToReachTarget: Math.max(0, classesNeededToReachTarget)
  };
}
```

---

### 3. Precision Percentage Change Calculator

Calculates absolute difference, relative percentage change, and step-by-step mathematical working:

```typescript
export function calculatePercentageChange(originalValue: number, newValue: number) {
  const absoluteDifference = newValue - originalValue;
  const percentageChange = Number(((absoluteDifference / Math.abs(originalValue)) * 100).toFixed(4));
  const isIncrease = percentageChange > 0;

  return {
    absoluteDifference,
    percentageChange,
    direction: isIncrease ? 'increase' : 'decrease',
    formula: `|${newValue} - ${originalValue}| / |${originalValue}| * 100`
  };
}
```

---

## Contributing

We welcome additions of verified mathematical formulas, engineering algorithms, and educational unit conversions.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/new-formula`)
3. Commit your Changes (`git commit -m 'Add new formula algorithm'`)
4. Push to the Branch (`git push origin feature/new-formula`)
5. Open a Pull Request

---

## License

Distributed under the MIT License. See `LICENSE` for more information.

Maintained by the [CalcDigi Engineering Team](https://www.calcdigi.com).
