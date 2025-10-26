# Helical Gear Calculator Wiki

Welcome to the official wiki for the Helical Gear Calculator! This tool helps machinists and engineers calculate the correct change gears for cutting helical gears on manual milling machines.

## Quick Links

- [[User Guide]] - How to use the calculator
- [[Theory and Formulas]] - Mathematical background
- [[Supported Machines]] - Compatible equipment
- [[Troubleshooting]] - Common issues and solutions
- [[FAQ]] - Frequently asked questions

## About This Project

This open-source calculator automates the complex process of determining change gear combinations for helical gear cutting, saving time and reducing errors in machine setup.

**Features:**
- Instant gear ratio calculations
- Error percentage display
- Support for standard gear sets
- Cross-platform compatibility

## Getting Started

1. **Use Online**: Visit our [GitHub Pages site](https://yourusername.github.io/Helical-Gear-Calculator)
2. **Run Locally**: Clone the repository and open `index.html`
3. **Read the [[User Guide]]** for detailed instructions

## Contributing

Found a bug? Have a feature request? Please:
1. Check the [[FAQ]] and [[Troubleshooting]] pages
2. Create an [issue](https://github.com/yourusername/Helical-Gear-Calculator/issues)
3. Or submit a pull request!

---
*Last updated: {{current date}}*


# User Guide

## Overview

The Helical Gear Calculator simplifies the process of determining change gears for helical gear cutting operations.

## Step-by-Step Instructions

### 1. Input Parameters

**Desired Helix Length (Lead)**
- Enter the linear travel per revolution you want to achieve
- Measured in millimeters (mm)
- Example: 56.0 mm

**Leadscrew Pitch**
- The pitch of your milling machine's leadscrew
- Common values: 4 mm, 4.5 mm, 5 mm, 10 mm
- Check your machine's specifications

**Dividing Head Ratio**
- Typically 40:1 for standard dividing heads
- Other common ratios: 60:1, 90:1
- Default is 40

### 2. Understanding Results

**Gear Configuration**`[text](url)`



2. Verify gear engagement and backlash
3. Perform test cuts if possible

## Example Calculation

**Input:**
- Desired Lead: 56.0 mm
- Leadscrew Pitch: 4.5 mm  
- Dividing Head Ratio: 40

**Output:**
- Gear Set: 20 × 90 / 20 × 28
- Actual Lead: 56.000 mm
- Error: 0.000%

## Video Tutorial

[Link to video demonstration when available]



# Theory and Formulas

## Fundamental Principles

### Kinematic Chain

The relationship between workpiece rotation and table movement is governed by:

\[ L = \frac{C_m}{R} \]

Where:
- \( L \) = Desired helical lead (mm)
- \( C_m \) = Machine lead constant
- \( R \) = Gear ratio between spindle and leadscrew

### Machine Lead Constant

\[ C_m = P \times N \]

Where:
- \( P \) = Leadscrew pitch (mm)
- \( N \) = Dividing head ratio (typically 40:1)

### Gear Ratio

\[ R = \frac{Z_A \times Z_C}{Z_B \times Z_D} \]

Where \( Z_A, Z_B, Z_C, Z_D \) are tooth counts of gears A, B, C, D.

### Complete Formula

\[ L = \frac{P \times N}{\frac{Z_A \times Z_C}{Z_B \times Z_D}} \]

## Algorithm

The calculator uses this process:

1. Calculate target ratio: \( R_{target} = \frac{P \times N}{L} \)
2. Search through standard gear combinations
3. Find combination where \( \frac{Z_A \times Z_C}{Z_B \times Z_D} \approx R_{target} \)
4. Minimize error: \( \text{Error} = \frac{|L_{actual} - L|}{L} \times 100\% \)

## Standard Gear Sets

The calculator includes these common tooth counts:





## Practical Considerations

- **Backlash**: Always account for gear backlash in setup
- **Gear Availability**: Results are limited to standard gear sets
- **Tolerance**: < 0.1% error is typically acceptable for most applications

# Supported Machines

## Universal Milling Machines

### Bridgeport Series
- **Bridgeport Series I & II**
- Standard leadscrew pitch: 5 mm (0.200 inches)
- Compatible with 40:1 dividing heads

### European Machines
- **Dufour, Hermle, Maho**
- Common leadscrew pitch: 4 mm or 4.5 mm
- Typically use 40:1 dividing heads

### Asian Machines
- **First, Kent, Maxmill**
- Leadscrew pitch: 5 mm standard
- Compatible with standard dividing heads

## Dividing Heads

### Standard 40:1 Heads
- **Ellis, Vertex, Phase II**
- Most common in home shops and schools
- Perfect compatibility

### Other Ratios
- **60:1 Dividing Heads**: Update ratio in calculator
- **90:1 Dividing Heads**: Less common but supported

## Custom Setups

The calculator can be adapted for:
- **Right-angle attachments** with gear drives
- **Custom dividing heads** with known ratios
- **CNC retrofits** with manual gear capabilities

## Verification

Always verify:
1. Your machine's actual leadscrew pitch
2. Dividing head ratio (usually marked on housing)
3. Available change gears in your set

# Frequently Asked Questions

## General Questions

**Q: Is this calculator free to use?**
A: Yes! This is open-source software released under the MIT License.

**Q: What browsers are supported?**
A: All modern browsers including Chrome, Firefox, Safari, and Edge.

**Q: Can I use this on my phone?**
A: Yes, the calculator is mobile-responsive.

## Technical Questions

**Q: My gear combination isn't available, what should I do?**
A: Try these solutions:
   - Use a combination with slightly higher error
   - Check if you can borrow gears from another set
   - Consider making custom gears for critical applications

**Q: Why is the error not zero?**
A: Perfect combinations are only possible with specific lead values. Error under 0.1% is typically acceptable.

**Q: Can I add custom gear sizes?**
A: Currently, the calculator uses standard gear sets. You can modify the source code to add custom sizes.

## Machine Setup Questions

**Q: How do I determine my leadscrew pitch?**
A: 
1. Measure the distance the table moves in one revolution
2. Check your machine's manual
3. Common pitches: 4mm, 4.5mm, 5mm, 10mm

**Q: What if my dividing head has a different ratio?**
A: Simply change the "Dividing Head Ratio" input to match your equipment.

**Q: The gears don't mesh properly, what's wrong?**
A: 
- Check gear orientation and spacing
- Ensure proper gear train arrangement
- Verify you have the correct gear sizes

