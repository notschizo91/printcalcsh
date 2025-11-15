# 3D Print Farm Profit Calculator

A comprehensive web-based calculator for 3D printing businesses to calculate costs, profits, and margins with optional electricity cost tracking.

## Features

### Core Calculations
- **Material Cost**: Calculate based on material cost per KG and grams used
- **Print Time**: Factor in how long each print takes
- **Labor Cost**: Optional labor rate per hour
- **Additional Costs**: Include packaging, shipping, or other expenses
- **Quantity Support**: Calculate for multiple units at once

### Optional Electricity Cost Tracking ⚡
- Toggle on/off with a simple checkbox
- **Power Consumption**: Input your printer's wattage (typical: 200-300W)
- **Energy Cost**: Enter your electricity rate ($/kWh)
- **Automatic Calculation**: Computes total electricity cost based on print time
- **Real-time Display**: Shows electricity cost separately when enabled
- **Smart Integration**: Only factors into total cost when enabled

### Results Dashboard
- Total Material Cost
- Total Labor Cost
- Total Cost (including electricity if enabled)
- Total Revenue
- Profit (color-coded: green for positive, red for negative)
- Profit Margin percentage

## How to Use

1. **Open** `index.html` in any modern web browser
2. **Enter** your material costs, print settings, and pricing
3. **Optional**: Check "Include electricity cost" to add power consumption calculations
   - Input your printer's wattage
   - Enter your electricity rate
   - The calculator automatically computes and includes electricity cost
4. **View** real-time results as you type
5. **Adjust** values to optimize your pricing strategy

## Electricity Cost Feature

The electricity cost calculator helps you understand the true cost of running your 3D printer:

```
Electricity Cost = (Power in Watts / 1000) × Print Time (hours) × Energy Rate ($/kWh) × Quantity
```

**Example:**
- Power: 250W
- Print Time: 5 hours
- Energy Rate: $0.12/kWh
- Quantity: 1

**Calculation:** (250/1000) × 5 × 0.12 = $0.15

This feature only affects your calculations when explicitly enabled, allowing you to:
- Compare costs with and without electricity
- Understand your true operating costs
- Make informed pricing decisions
- Track energy efficiency

## Technology Stack

- **HTML5**: Semantic structure
- **CSS3**: Modern, responsive design with gradients and animations
- **Vanilla JavaScript**: Real-time calculations with no dependencies
- **Mobile Responsive**: Works on all device sizes

## Deployment

This is a static website that can be deployed to:
- GitHub Pages
- Netlify
- Vercel
- Any web hosting service

Simply upload the `index.html` file or point your hosting service to this repository.

## Browser Compatibility

Works on all modern browsers:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

## Future Enhancements

- [ ] Save/load calculator presets
- [ ] Export calculations to PDF
- [ ] Multi-printer farm calculations
- [ ] Failure rate adjustments
- [ ] Material waste factor
- [ ] Print success tracking
- [ ] Monthly/yearly profit projections

## Contributing

Feel free to fork this repository and submit pull requests for improvements!

## License

MIT License - Free to use and modify for your business needs.

---

Built with ❤️ for the 3D printing community
