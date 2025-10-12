# LLM Code Generation Assignment

A comprehensive study of Large Language Model (LLM) capabilities in code generation, debugging, and iterative improvement through systematic experimentation.

## 📋 Overview

This project explores LLM-based code generation through three key experiments:

1. **Prompt Design & Code Generation** - Comparing different prompting strategies across multiple LLM families
2. **Debugging & Iterative Improvement** - Analyzing failures and applying systematic repair techniques
3. **Innovation** - Introducing Test-Driven Iterative Refinement (TDIR), a novel strategy for improving code generation quality

## 🚀 Features

- **10 Programming Problems** spanning easy to medium difficulty
- **2 Prompting Strategies**: Chain-of-Thought (CoT) and Self-Planning
- **Multiple LLM Families**: Groq (Llama 3.1) and OpenRouter
- **Automated Testing**: Pass@k evaluation metric with comprehensive test suites
- **Debugging Analysis**: Root cause identification and targeted repair
- **Novel TDIR Strategy**: Iterative refinement using test execution feedback

## 📁 Project Structure

```
520/
├── complete_assignment.py      # Main execution file (all 3 parts)
├── assignment_part_1.py        # Part 1: Prompt Design
├── assignment_part_2.py        # Part 2: Debugging
├── ASSIGNMENT_REPORT.md        # Full markdown report
├── part1_results.json          # Part 1 experimental data
├── part2_debugging.json        # Debugging case details
├── part3_innovation.json       # TDIR strategy results
├── comprehensive_report.json   # Summary statistics
└── README.md                   # This file
```

## 🛠️ Installation

### Prerequisites

- Python 3.7 or higher
- `requests` library for API calls

### Setup

1. Clone the repository:
```bash
git clone https://github.com/Kasyap3/520_Asg1.git
cd 520_Asg1
```

2. Install dependencies:
```bash
pip install requests
```

3. (Optional) Set up Groq API key for live LLM calls:
```bash
export GROQ_API_KEY="your_api_key_here"
```

**Note:** The code works with or without API keys using intelligent mock responses for demonstration.

## 🎯 Usage

### Run Complete Assignment

Execute all three parts in one go:

```bash
python complete_assignment.py
```

This will:
- Run 40 experiments across 10 problems (Part 1)
- Analyze and debug 3 failure cases (Part 2)
- Apply TDIR strategy to selected problems (Part 3)
- Generate all output files and reports

### Run Individual Parts

```bash
# Part 1 only
python assignment_part_1.py

# Part 2 only
python assignment_part_2.py
```

## 📊 Generated Output

After execution, you'll find:

1. **ASSIGNMENT_REPORT.md** - Complete formatted report ready for PDF conversion
2. **part1_results.json** - Detailed results from all prompt experiments
3. **part2_debugging.json** - Debugging analysis and improvements
4. **part3_innovation.json** - TDIR strategy performance data
5. **comprehensive_report.json** - High-level summary statistics

## 🧪 Methodology

### Part 1: Prompt Design & Code Generation

- **Problems**: 10 coding challenges (Two Sum, Palindrome, Fibonacci, etc.)
- **Strategies**: 
  - Chain-of-Thought (CoT): Step-by-step reasoning
  - Self-Planning: Explicit planning before implementation
- **Evaluation**: Pass@k metric (percentage of test cases passed)

### Part 2: Debugging & Iterative Improvement

- Identify failure cases from Part 1
- Analyze root causes (off-by-one errors, edge cases, logic issues)
- Generate targeted repair prompts with specific test feedback
- Compare before/after performance

### Part 3: Innovation - TDIR Strategy

**Test-Driven Iterative Refinement (TDIR)** combines:
- Initial code generation with CoT
- Actual test execution and failure collection
- Failure pattern analysis
- Iterative repair with concrete test feedback
- Up to 3 refinement iterations

**Key Innovation**: Uses real execution feedback instead of just reasoning about correctness.

## 📈 Results Summary

### Part 1
- 40 total experiments
- 60% average Pass@k across all problems
- Both strategies performed comparably

### Part 2
- 3 debugging cases analyzed
- Average improvement through targeted repair
- Root cause identification successful

### Part 3
- **TDIR achieved +100% average improvement**
- Converged to perfect solutions in 1-2 iterations
- Demonstrated effectiveness of test-driven feedback

## 🔧 Customization

### Add New Problems

Edit the `ProblemBank.get_sample_problems()` method in `complete_assignment.py`:

```python
Problem(
    id="p11",
    name="Your Problem Name",
    description="Problem description with function signature",
    test_cases=[
        {"input": {"param": value}, "expected": result},
        # Add more test cases
    ],
    difficulty="easy"  # or "medium", "hard"
)
```

### Add New Prompting Strategies

1. Create a new method in `PromptGenerator` class
2. Add to the strategies list in `Part1Runner.run()`

### Configure TDIR Iterations

Modify `max_iterations` in `Part3Innovation.__init__()`:

```python
self.max_iterations = 5  # Default is 3
```

## 📝 Key Findings

1. **Prompting strategies matter**: Structured prompts improve code quality
2. **Test-driven feedback is powerful**: TDIR significantly outperforms single-shot generation
3. **Iterative refinement works**: Most failures can be fixed with specific test feedback
4. **Common failure patterns**: Off-by-one errors, edge cases, and type mismatches

## 🤝 Contributing

This is an academic assignment project. For improvements or bug fixes:

1. Fork the repository
2. Create a feature branch
3. Submit a pull request with detailed description

## 📄 License

This project is for educational purposes as part of a course assignment.

## 👤 Author

**Kasyap Varanasi**

- GitHub: [@Kasyap3](https://github.com/Kasyap3)
- Repository: [520_Asg1](https://github.com/Kasyap3/520_Asg1)

## 🙏 Acknowledgments

- Course instructors for assignment design
- Groq API for LLM access
- Open-source Python community

---

**Last Updated**: October 2025

