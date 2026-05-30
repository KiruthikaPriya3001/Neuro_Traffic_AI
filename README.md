# Neuro Traffic System - AI-Powered Traffic Management

A real-time traffic management system that uses AI to detect ambulances in uploaded images and automatically adjusts traffic signals to clear the way for emergency vehicles.

## Features

### 🖼️ Image Upload & Analysis
- **Drag & Drop** or click to upload traffic images
- **AI-Powered Detection** - Analyzes images for ambulance presence
- **Real-time Processing** - Shows analysis progress and results
- **Visual Feedback** - Clear indicators when ambulance is detected

### 🚦 Intelligent Traffic Control
- **Automatic Signal Adjustment** - When ambulance detected:
  - Ambulance route → **GREEN** (cleared)
  - All other routes → **RED** (stopped)
- **Real-time Updates** - Traffic lights update every 3 seconds
- **Vehicle Count Tracking** - Monitors waiting vehicles per direction

### 🎬 Cinematic 3D Visualization
- **Night Scene** - Realistic night-time intersection
- **Dynamic Camera** - Auto-follows ambulance with multiple cinematic angles:
  - Wide establishing shot
  - Side tracking
  - Behind following
  - Overhead view
  - Side tracking
- **Animated Ambulance** - Smooth crossing animation with:
  - Flashing blue emergency lights
  - Realistic movement (slow approach → clear intersection → exit)
  - Bounce and rotation effects
- **Traffic Simulation** - Multiple vehicles waiting at signals
- **Glowing Road Markings** - Enhanced visual effects

## How It Works

1. **Upload Image** - User uploads a traffic scene image
2. **AI Analysis** - System analyzes image for ambulance detection
3. **Automatic Response** - If ambulance detected:
   - Traffic lights automatically adjust
   - Ambulance route turns green
   - Other routes turn red
   - 3D view shows cinematic ambulance crossing
4. **Real-time Monitoring** - System continuously monitors and updates

## Technology Stack

- **React 18** - UI Framework
- **TypeScript** - Type Safety
- **Three.js** - 3D Visualization
- **Vite** - Build Tool
- **Tailwind CSS** - Styling
- **Lucide React** - Icons

## Getting Started

### Installation

```bash
cd project
npm install
```

### Development

```bash
npm run dev
```

```
4. **Setup Database (Optional)**

   By default, the backend uses a local JSON file for data storage. To tackle production workloads, you can switch to PostgreSQL:

   - Install PostgreSQL.
   - Create a database (e.g., `neuro_traffic`).
   - Create a `.env` file in `project/backend` with:
     ```env
     DATABASE_URL=postgres://user:password@localhost:5432/neuro_traffic
     ```
   - Restart the backend server. The schema will be created automatically.

### Build

```bash
npm run build
```

## Usage

1. **Upload Traffic Image**
   - Click "Select Image" or drag & drop an image
   - Supported formats: JPG, PNG, GIF, etc.

2. **Analyze Image**
   - Click "Analyze for Ambulance"
   - Wait for AI analysis (2 seconds)
   - View detection results

3. **Watch the Magic**
   - If ambulance detected:
     - Traffic lights automatically adjust
     - 3D view shows cinematic ambulance crossing
     - Camera follows ambulance automatically
   - If no ambulance:
     - Normal traffic flow continues

4. **Manual Control**
   - Use "Ambulance Status" panel to manually activate/deactivate
   - Select specific route if needed

## Project Structure

```
project/
├── src/
│   ├── components/
│   │   ├── ImageUpload.tsx      # Image upload & analysis
│   │   ├── Dashboard.tsx         # Main dashboard
│   │   ├── Traffic3DView.tsx    # 3D visualization
│   │   ├── TrafficLightGrid.tsx # Traffic light display
│   │   ├── AmbulanceStatus.tsx  # Ambulance control panel
│   │   └── ...
│   ├── App.tsx
│   └── main.tsx
└── package.json
```

## Future Enhancements

- [ ] Real ML model integration (YOLO, TensorFlow)
- [ ] Multiple ambulance detection
- [ ] Traffic density analysis
- [ ] Weather condition integration
- [ ] Historical data tracking
- [ ] Mobile app version

## Notes

- Current implementation uses mock detection for demo purposes
- Replace `detectAmbulance` function in `ImageUpload.tsx` with real ML API
- 3D visualization automatically activates when ambulance is detected
- Camera controls are disabled during cinematic mode

## License

MIT License

