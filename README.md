# SART-2 Video Experiment Suite

## Overview

The SART-2 Video Experiment Suite is designed to measure sustained attention and response inhibition through a digit-based task that interrupts video viewing at predetermined intervals. The experiment combines passive video watching with active cognitive tasks to simulate real-world attention scenarios.

## Experiment Structure

### 1. Training Phase
- **Purpose**: Familiarize participants with SART task
- **Duration**: 18 questions (scaled by speed multiplier)
- **Task**: Press SPACEBAR for digits 1-9, except digit 3, immediate visual feedback on responses

### 2. Initial Video Phase
- **Purpose**: Establish baseline physiological measurements
- **Duration**: 15 minutes (scaled by speed multiplier)

### 3. Main Video Phases (Phase 1 & 2)
- **Purpose**: Test attention during video viewing
- **Duration**: 25 minutes each (scaled by speed multiplier)
- **SART Interruptions**: Two SART rounds per phase, SART Round 1 at 3 minutes, SART Round 2 at 12 minutes

### 4. SART Task Details
- **Stimuli**: Digits 1-9 in varying sizes
- **Font Sizes**: 5 different sizes randomly presented:
  - Size 1: 48px
  - Size 2: 72px
  - Size 3: 94px
  - Size 4: 100px
  - Size 5: 120px
- **Trial Structure**: Each trial consists of two phases:
  - **Digit Display**: 250ms (0.25 seconds) - digit is shown and participants can respond
  - **Feedback Circle**: 100ms (0.1 seconds) - colored circle shows correct/incorrect response
- **Total Trial Duration**: 1.15 seconds (includes digit display, feedback, and inter-trial interval)
- **No-Go Target**: Digit 3 (participants must NOT respond)
- **Go Targets**: Digits 1, 2, 4, 5, 6, 7, 8, 9 (participants MUST respond)
- **Feedback**: Visual feedback after each response (green for correct, red for incorrect)

## Technical Specifications

### File Structure
```
sonophoresis-full-exp/
├── index.html              # Main experiment file
├── cat_video_compressed_crf.mp4  # Compressed video stimulus
├── README.md               # This documentation
└── [other files]           # Additional project files
```

### Browser Requirements
- **Modern Browser**: Chrome, Firefox, Safari, Edge
- **HTML5 Video Support**: Required for video playback
- **JavaScript Enabled**: Required for experiment functionality
- **Fullscreen API**: Required for immersive experience

### Video Specifications
- **Format**: MP4 (H.264 codec)
- **Compression**: CRF 28 for optimal quality/size balance
- **Target Size**: ≤1000 MiB for web compatibility
- **Loop**: Continuous playback throughout phases

## Running the Experiment

### Participant Instructions
1. **Training**: Complete practice trials to understand the task
2. **Video Watching**: Watch the video content passively
3. **SART Tasks**: When video pauses, respond to digits as instructed
4. **Completion**: Download results when experiment finishes

### Experimenter Controls
- **Speed Selection**: Choose appropriate speed for testing
- **Data Export**: Download CSV results after each experiment
- **Multiple Runs**: Conduct multiple experiments with automatic numbering
- **Moderator Controls**: Press 'P' key to continue after device adjustments during moderator interruption screens

## Data Output

### CSV File Format
```csv
experiment_number,block_name,block_number,trial_type,digit,size,correct,rt,time,round
1,training,1,1,5,3,1,450,1234567890,
1,experiment,2,0,3,2,1,0,1234567891,1
1,experiment,2,1,7,4,1,320,1234567892,1
```

### Data Fields
- **experiment_number**: Sequential experiment identifier
- **block_name**: "training" or "experiment"
- **block_number**: 1 for training, 2 for main experiment
- **trial_type**: 0 for no-go (digit 3), 1 for go (other digits)
- **digit**: Digit presented (1-9)
- **size**: Digit size (1-5)
- **correct**: 1 for correct response, 0 for incorrect
- **rt**: Reaction time in milliseconds
- **time**: Timestamp of trial
- **round**: SART round number (1-4, null for training)

## Customization

### Modifying Speed Settings
Speed settings are easily configurable through the UI:
- **Normal Speed**: `SPEED_MULTIPLIER = 1`
- **10x Faster**: `SPEED_MULTIPLIER = 10`
- **60x Faster**: `SPEED_MULTIPLIER = 60`

### Adjusting Timing
Key timing variables (automatically scaled by speed):
- `INITIAL_VIDEO_DURATION`: 15 minutes base
- `PHASE_DURATION`: 25 minutes base
- `SART_1_TIME`: 3 minutes into phase
- `SART_2_TIME`: 12 minutes into phase

### Question Counts
Automatically scaled question counts:
- `TRAINING_QUESTIONS`: 18 questions base
- `SART_QUESTIONS`: 225 questions base

## Troubleshooting

### Common Issues
1. **Video Not Playing**: Check file path and browser video support
2. **Timer Issues**: Ensure JavaScript is enabled
3. **Fullscreen Problems**: Allow browser permissions
4. **Data Export Fails**: Check browser download settings

### Performance Optimization
- **Video Compression**: Use CRF 28 for optimal balance
- **Browser Cache**: Clear cache if experiencing issues
- **System Resources**: Ensure adequate RAM for video playback

### Browser Compatibility
- **Modern Standards**: HTML5, CSS3, ES6+
- **Cross-browser**: Tested on major browsers
- **Mobile Considerations**: Desktop-optimized design
