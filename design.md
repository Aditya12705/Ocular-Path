# Design Document

## Overview

Ocular-Path is an edge-native, privacy-preserving neurological screening SDK that integrates into public digital infrastructure to passively analyze eye-movement patterns during normal user interactions. The system is designed to detect potential early biomarkers of neurodegenerative diseases through longitudinal analysis of saccadic eye movements, without storing raw video or requiring cloud connectivity.

The architecture follows a modular, layered design with clear separation between hardware abstraction, eye-tracking, AI inference, data management, and integration interfaces. All processing occurs on-device using lightweight Edge AI frameworks (TensorFlow Lite or MediaPipe), ensuring privacy compliance with India's DPDP Act (2023) and CDSCO guidelines for Class B medical device software.

Key design principles:
- **Privacy by Design**: No raw video storage, only anonymized motion coordinates
- **Edge-First Architecture**: All AI inference on-device, no cloud dependencies
- **Minimal Footprint**: ≤10MB SDK size, configurable resource limits
- **Graceful Degradation**: Failures do not disrupt host device primary functions
- **Regulatory Compliance**: Built-in audit logging, consent management, and data protection
- **Screening-Level Sensitivity**: Designed for population screening, not clinical diagnosis

## Architecture

### High-Level Architecture

The Ocular-Path SDK consists of six primary layers:

```
┌─────────────────────────────────────────────────────────────┐
│                    Integration Layer                         │
│  (Public APIs, Callbacks, Configuration Management)          │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                   Session Management Layer                   │
│  (Consent, Lifecycle, Alert Generation, Audit Logging)       │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                  Analysis & Inference Layer                  │
│  (Anomaly Detection, Longitudinal Tracking, Scoring)         │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                  Eye Movement Processing Layer               │
│  (Saccade Detection, Feature Extraction, Pattern Analysis)   │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                  Eye Tracking & Capture Layer                │
│  (Camera Access, Face/Eye Detection, Coordinate Extraction)  │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                   Hardware Abstraction Layer                 │
│  (Camera HAL, Storage, Crypto, Resource Management)          │
└─────────────────────────────────────────────────────────────┘
```

### Component Interaction Flow

```mermaid
sequenceDiagram
    participant Host as Host Device
    participant SDK as Ocular-Path SDK
    participant HAL as Hardware Layer
    participant Tracker as Eye Tracker
    participant Analyzer as Analyzer
    participant Storage as Secure Storage

    Host->>SDK: Initialize SDK
    SDK->>HAL: Verify Hardware Requirements
    HAL-->>SDK: Hardware Status
    
    Host->>SDK: Start Session (with consent)
    SDK->>Tracker: Begin Eye Capture
    
    loop During Session
        Tracker->>HAL: Capture Frame
        HAL-->>Tracker: Frame Data
        Tracker->>Tracker: Extract Motion Coordinates
        Tracker->>Analyzer: Send Coordinates
        Analyzer->>Analyzer: Detect Saccades
    end
    
    Host->>SDK: End Session
    Analyzer->>Analyzer: Compute Anomaly Score
    Analyzer->>Storage: Store Anonymized Session
    Storage->>Storage: Encrypt & Persist
    
    Analyzer->>Analyzer: Check Longitudinal Trends
    alt Alert Threshold Met
        Analyzer->>SDK: Generate Screening Alert
        SDK->>Host: Return Alert
    end
```

## Components and Interfaces

### 1. Hardware Abstraction Layer (HAL)

**Responsibility**: Provides platform-independent access to camera, storage, cryptography, and resource monitoring.

**Key Interfaces**:

```typescript
interface CameraHAL {
  // Verify camera meets minimum requirements
  verifyCameraCapabilities(): HardwareStatus;
  
  // Check frame rate support
  supportsFrameRate(fps: number): boolean;
  
  // Assess lighting conditions
  assessLighting(): LightingStatus;
  
  // Verify camera alignment
  verifyCameraAlignment(): AlignmentStatus;
  
  // Access camera stream
  openCameraStream(config: CameraConfig): CameraStream;
  
  // Release camera resources
  closeCameraStream(stream: CameraStream): void;
}

interface StorageHAL {
  // Write encrypted data
  writeSecure(key: string, data: Buffer, encryption: EncryptionConfig): Result;
  
  // Read encrypted data
  readSecure(key: string, encryption: EncryptionConfig): Result<Buffer>;
  
  // Secure deletion with overwrite
  secureDelete(key: string): Result;
  
  // Check available storage
  getAvailableStorage(): number;
}

interface CryptoHAL {
  // Generate secure random identifier
  generateSecureId(): string;
  
  // Encrypt data with available algorithm
  encrypt(data: Buffer, config: EncryptionConfig): Buffer;
  
  // Decrypt data
  decrypt(data: Buffer, config: EncryptionConfig): Buffer;
  
  // Get supported encryption algorithms
  getSupportedAlgorithms(): EncryptionAlgorithm[];
}

interface ResourceMonitor {
  // Get current CPU usage
  getCPUUsage(): number;
  
  // Get current memory usage
  getMemoryUsage(): number;
  
  // Check if resources available for SDK
  canAllocateResources(required: ResourceRequirements): boolean;
  
  // Register for resource pressure notifications
  onResourcePressure(callback: () => void): void;
}
```

### 2. Eye Tracking & Capture Layer

**Responsibility**: Captures video frames, detects faces and eyes, extracts gaze coordinates without storing raw video.

**Key Interfaces**:

```typescript
interface EyeTracker {
  // Initialize eye tracking with Edge AI framework
  initialize(framework: AIFramework): Result;
  
  // Start tracking session
  startTracking(config: TrackingConfig): Result;
  
  // Process single frame and extract coordinates
  processFrame(frame: VideoFrame): MotionCoordinates | null;
  
  // Stop tracking and cleanup
  stopTracking(): void;
  
  // Get tracking quality metrics
  getTrackingQuality(): QualityMetrics;
}

interface FaceDetector {
  // Detect face in frame
  detectFace(frame: VideoFrame): FaceRegion | null;
  
  // Detect eyes within face region
  detectEyes(face: FaceRegion): EyeRegions | null;
}

interface GazeEstimator {
  // Estimate gaze direction from eye regions
  estimateGaze(eyes: EyeRegions): GazeVector;
  
  // Convert gaze to screen coordinates
  gazeToScreenCoordinates(gaze: GazeVector, screenDimensions: Dimensions): Point2D;
}

// Data structures
interface MotionCoordinates {
  timestamp: number;
  leftEye: Point2D | null;
  rightEye: Point2D | null;
  gazePoint: Point2D;
  confidence: number;
}
```

### 3. Eye Movement Processing Layer

**Responsibility**: Analyzes motion coordinates to detect saccades, compute features, and identify patterns.

**Key Interfaces**:

```typescript
interface SaccadeDetector {
  // Detect saccades from coordinate stream
  detectSaccades(coordinates: MotionCoordinates[]): Saccade[];
  
  // Classify saccade type
  classifySaccade(saccade: Saccade): SaccadeType;
}

interface FeatureExtractor {
  // Extract velocity features
  computeVelocity(saccade: Saccade): VelocityMetrics;
  
  // Extract amplitude features
  computeAmplitude(saccade: Saccade): number;
  
  // Extract duration features
  computeDuration(saccade: Saccade): number;
  
  // Extract directional features
  computeDirectionalMetrics(saccades: Saccade[]): DirectionalMetrics;
  
  // Compute comprehensive feature vector
  extractFeatureVector(session: SessionData): FeatureVector;
}

interface PatternAnalyzer {
  // Analyze patterns consistent with antisaccadic behavior
  analyzeAntisaccadicPatterns(saccades: Saccade[], uiEvents: UIEvent[]): AntisaccadeMetrics;
  
  // Compute response timing metrics
  computeResponseTiming(saccades: Saccade[], uiEvents: UIEvent[]): TimingMetrics;
  
  // Assess directional consistency
  assessDirectionalConsistency(saccades: Saccade[]): ConsistencyScore;
}

// Data structures
interface Saccade {
  startTime: number;
  endTime: number;
  startPoint: Point2D;
  endPoint: Point2D;
  velocity: number;
  amplitude: number;
  direction: number; // radians
}

interface FeatureVector {
  meanVelocity: number;
  velocityVariance: number;
  meanAmplitude: number;
  amplitudeVariance: number;
  meanDuration: number;
  saccadeRate: number;
  directionalConsistency: number;
  antisaccadeMetrics: AntisaccadeMetrics;
}
```

### 4. Analysis & Inference Layer

**Responsibility**: Performs AI-based anomaly detection, manages longitudinal tracking, generates screening alerts.

**Key Interfaces**:

```typescript
interface AnomalyDetector {
  // Load AI model for anomaly detection
  loadModel(framework: AIFramework): Result;
  
  // Compute anomaly score for feature vector
  computeAnomalyScore(features: FeatureVector): AnomalyScore;
  
  // Get model metadata
  getModelInfo(): ModelMetadata;
}

interface LongitudinalTracker {
  // Store session data
  storeSession(sessionId: string, data: SessionData): Result;
  
  // Retrieve historical sessions for user
  getHistoricalSessions(userId: string, timeWindow: TimeWindow): SessionData[];
  
  // Compute baseline from historical data
  computeBaseline(sessions: SessionData[]): Baseline;
  
  // Compare current session against baseline
  compareToBaseline(current: SessionData, baseline: Baseline): DeviationScore;
  
  // Identify persistent anomalies
  detectPersistentAnomalies(sessions: SessionData[]): PersistentAnomalyResult;
  
  // Clean up old session data
  pruneOldSessions(retentionDays: number): number;
}

interface AlertGenerator {
  // Check if alert criteria met
  shouldGenerateAlert(anomalyHistory: AnomalyScore[], config: AlertConfig): boolean;
  
  // Generate screening alert
  generateAlert(reason: AlertReason): ScreeningAlert;
  
  // Format alert message for display
  formatAlertMessage(alert: ScreeningAlert, language: string): string;
}

// Data structures
interface SessionData {
  sessionId: string;
  timestamp: number;
  features: FeatureVector;
  anomalyScore: AnomalyScore;
  quality: QualityMetrics;
}

interface AnomalyScore {
  overallScore: number; // 0-1, higher = more anomalous
  componentScores: {
    velocity: number;
    amplitude: number;
    timing: number;
    directional: number;
  };
  confidence: number;
}

interface ScreeningAlert {
  alertId: string;
  timestamp: number;
  severity: AlertSeverity;
  message: string;
  supportingSessions: string[];
}
```

### 5. Session Management Layer

**Responsibility**: Manages session lifecycle, consent, audit logging, and coordinates between components.

**Key Interfaces**:

```typescript
interface SessionManager {
  // Initialize new session
  initializeSession(config: SessionConfig): SessionContext;
  
  // Request user consent
  requestConsent(context: SessionContext): ConsentResult;
  
  // Start screening session
  startSession(context: SessionContext): Result;
  
  // End screening session
  endSession(context: SessionContext): SessionResult;
  
  // Handle session errors
  handleError(context: SessionContext, error: Error): void;
}

interface ConsentManager {
  // Display consent UI
  displayConsentUI(language: string): void;
  
  // Record consent decision
  recordConsent(decision: ConsentDecision): void;
  
  // Check if consent valid
  hasValidConsent(userId: string): boolean;
}

interface AuditLogger {
  // Log consent event
  logConsent(userId: string, decision: ConsentDecision): void;
  
  // Log screening alert
  logAlert(alert: ScreeningAlert): void;
  
  // Log system event
  logSystemEvent(event: SystemEvent): void;
  
  // Retrieve audit logs
  getAuditLogs(filter: AuditFilter): AuditLog[];
  
  // Archive old logs
  archiveLogs(retentionDays: number): number;
}

interface StatisticsAggregator {
  // Aggregate device-level statistics
  aggregateDeviceStats(deviceId: string, timeWindow: TimeWindow): DeviceStatistics;
  
  // Check if aggregation enabled
  isAggregationEnabled(): boolean;
  
  // Export aggregated statistics
  exportStatistics(filter: StatisticsFilter): AggregatedStatistics | null;
}
```

### 6. Integration Layer

**Responsibility**: Provides public SDK APIs for host device integration, configuration, and diagnostics.

**Key Interfaces**:

```typescript
interface OcularPathSDK {
  // Initialize SDK with configuration
  initialize(config: SDKConfig): InitializationResult;
  
  // Get SDK version and metadata
  getSDKInfo(): SDKInfo;
  
  // Start screening session
  startScreeningSession(callbacks: SessionCallbacks): SessionHandle;
  
  // End screening session
  endScreeningSession(handle: SessionHandle): SessionResult;
  
  // Query screening results
  getScreeningResults(handle: SessionHandle): ScreeningResults;
  
  // Run diagnostics
  runDiagnostics(): DiagnosticReport;
  
  // Configure SDK parameters
  configure(settings: SDKSettings): Result;
  
  // Shutdown SDK
  shutdown(): void;
}

interface SessionCallbacks {
  // Called when consent is completed
  onConsentCompleted?: (decision: ConsentDecision) => void;
  
  // Called when analysis completes
  onAnalysisCompleted?: (results: ScreeningResults) => void;
  
  // Called when alert generated
  onAlertGenerated?: (alert: ScreeningAlert) => void;
  
  // Called on error
  onError?: (error: SDKError) => void;
}

interface DiagnosticAPI {
  // Test camera capabilities
  testCamera(): DiagnosticResult;
  
  // Test lighting conditions
  testLighting(): DiagnosticResult;
  
  // Test AI framework availability
  testAIFramework(): DiagnosticResult;
  
  // Test storage and encryption
  testStorage(): DiagnosticResult;
  
  // Run full diagnostic suite
  runFullDiagnostics(): DiagnosticReport;
}

interface CalibrationAPI {
  // Calibrate anomaly thresholds
  calibrateThresholds(samples: CalibrationSample[]): CalibrationResult;
  
  // Adjust sensitivity
  setSensitivity(level: SensitivityLevel): void;
  
  // Get current calibration
  getCalibration(): CalibrationSettings;
}
```

## Data Models

### Core Data Structures

```typescript
// Configuration
interface SDKConfig {
  deviceId: string;
  aiFramework: AIFramework; // 'tensorflow-lite' | 'mediapipe'
  resourceLimits: ResourceLimits;
  encryptionConfig: EncryptionConfig;
  retentionDays: number;
  alertThresholds: AlertThresholds;
  enableAggregation: boolean;
}

interface ResourceLimits {
  maxCPUPercent: number;
  maxMemoryMB: number;
  idleCPUPercent: number;
}

interface EncryptionConfig {
  algorithm: string; // 'AES-256' | 'AES-128' | 'ChaCha20'
  keyDerivation: string;
}

interface AlertThresholds {
  minSessions: number; // Default: 3
  timeWindowDays: number; // Default: 90
  anomalyScoreThreshold: number; // Default: 0.7
}

// Hardware Status
interface HardwareStatus {
  compatible: boolean;
  cameraFPS: number;
  lighting: LightingStatus;
  alignment: AlignmentStatus;
  issues: string[];
}

enum LightingStatus {
  Adequate = 'adequate',
  TooLow = 'too_low',
  TooHigh = 'too_high'
}

enum AlignmentStatus {
  Aligned = 'aligned',
  TooHigh = 'too_high',
  TooLow = 'too_low',
  Angled = 'angled'
}

// Session Data
interface SessionContext {
  sessionId: string;
  deviceId: string;
  startTime: number;
  consent: ConsentDecision | null;
  state: SessionState;
}

enum SessionState {
  Initialized = 'initialized',
  ConsentPending = 'consent_pending',
  Active = 'active',
  Analyzing = 'analyzing',
  Completed = 'completed',
  Failed = 'failed'
}

interface ConsentDecision {
  granted: boolean;
  timestamp: number;
  language: string;
}

// Results
interface ScreeningResults {
  sessionId: string;
  anomalyScore: AnomalyScore;
  alert: ScreeningAlert | null;
  quality: QualityMetrics;
  sessionCount: number;
}

interface QualityMetrics {
  trackingQuality: number; // 0-1
  dataCompleteness: number; // 0-1
  saccadeCount: number;
  sessionDuration: number;
}

// Audit and Statistics
interface AuditLog {
  timestamp: number;
  eventType: AuditEventType;
  deviceId: string;
  sessionId?: string;
  details: Record<string, any>;
}

enum AuditEventType {
  ConsentGranted = 'consent_granted',
  ConsentDenied = 'consent_denied',
  SessionStarted = 'session_started',
  SessionCompleted = 'session_completed',
  AlertGenerated = 'alert_generated',
  SystemError = 'system_error'
}

interface DeviceStatistics {
  deviceId: string;
  timeWindow: TimeWindow;
  totalSessions: number;
  alertCount: number;
  averageAnomalyScore: number;
  averageQuality: number;
}

interface AggregatedStatistics {
  timeWindow: TimeWindow;
  deviceCount: number;
  totalSessions: number;
  alertRate: number;
  averageAnomalyScore: number;
  // No individual session data
}

// Diagnostics
interface DiagnosticReport {
  timestamp: number;
  overallStatus: DiagnosticStatus;
  tests: DiagnosticResult[];
  recommendations: string[];
}

interface DiagnosticResult {
  testName: string;
  status: DiagnosticStatus;
  message: string;
  details: Record<string, any>;
}

enum DiagnosticStatus {
  Pass = 'pass',
  Warning = 'warning',
  Fail = 'fail'
}
```

### Data Storage Schema

The SDK maintains three primary data stores:

1. **Session Store** (Encrypted, 180-day retention):
```typescript
interface StoredSession {
  sessionId: string; // Cryptographically secure random ID
  deviceId: string;
  timestamp: number;
  featureVector: FeatureVector;
  anomalyScore: AnomalyScore;
  quality: QualityMetrics;
  // No raw video, no motion coordinates, no PII
}
```

2. **Audit Log Store** (Encrypted, configurable retention):
```typescript
interface StoredAuditLog {
  logId: string;
  timestamp: number;
  eventType: AuditEventType;
  deviceId: string;
  sessionId?: string;
  anonymizedDetails: Record<string, any>;
  // No PII, no biometric data
}
```

3. **Configuration Store** (Encrypted):
```typescript
interface StoredConfig {
  deviceId: string;
  sdkConfig: SDKConfig;
  calibration: CalibrationSettings;
  lastUpdated: number;
}
```

## 
Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

After analyzing the acceptance criteria, we have identified the following correctness properties that can be validated through property-based testing. These properties ensure the system behaves correctly across all valid inputs and scenarios.

### Privacy and Data Protection Properties

**Property 1: No raw video storage**
*For any* eye-tracking session, after the session completes, the storage system should contain no raw video frames, only anonymized motion coordinates.
**Validates: Requirements 3.1, 3.4**

**Property 2: No video transmission**
*For any* eye-tracking session, all network traffic during the session should contain zero video frame data or raw pixel data.
**Validates: Requirements 3.3**

**Property 3: PII-free storage**
*For any* stored motion coordinates or session data, the data should contain no personally identifiable information fields.
**Validates: Requirements 3.5**

**Property 4: Encrypted storage**
*For any* motion coordinates or session data written to persistent storage, the data should be encrypted using industry-standard encryption.
**Validates: Requirements 10.1**

**Property 5: Session ID unlinkability**
*For any* generated session identifier, the identifier should be cryptographically random and should not be derivable from or linkable to any user identifier.
**Validates: Requirements 10.2**

**Property 6: User ID separation**
*For any* stored longitudinal tracking data, the data should not contain any host device user identifiers.
**Validates: Requirements 10.3**

**Property 7: Audit log privacy**
*For any* audit log entry, the entry should contain no personally identifiable information or biometric data.
**Validates: Requirements 8.3**

### Consent and Session Management Properties

**Property 8: Consent before capture**
*For any* session initialization, eye-movement capture should not activate until consent is explicitly granted.
**Validates: Requirements 1.2**

**Property 9: No capture without consent**
*For any* session where consent is declined, no eye-movement capture or analysis should occur.
**Validates: Requirements 1.3**

**Property 10: Capture cleanup**
*For any* completed session, eye-movement capture should be deactivated and the host device should return to normal state.
**Validates: Requirements 1.4**

**Property 11: Multi-language consent**
*For any* supported language, the consent interface should contain text rendered in that language.
**Validates: Requirements 1.5**

**Property 12: Consent audit logging**
*For any* consent decision (granted or declined), an audit log entry with timestamp and consent status should be created.
**Validates: Requirements 8.1**

### Hardware Verification Properties

**Property 13: Camera FPS verification**
*For any* camera device, the SDK should correctly identify whether it supports at least 60 FPS based on its capabilities.
**Validates: Requirements 2.1**

**Property 14: Lighting assessment**
*For any* ambient lighting condition, the SDK should correctly assess whether it meets minimum illumination thresholds.
**Validates: Requirements 2.2**

**Property 15: Camera alignment verification**
*For any* camera angle, the SDK should correctly assess whether it is aligned within acceptable parameters.
**Validates: Requirements 2.3**

**Property 16: Hardware failure disables screening**
*For any* hardware requirement that is not met, the SDK should disable screening functionality and log the specific limitation.
**Validates: Requirements 2.4**

**Property 17: Hardware success enables screening**
*For any* device where all hardware requirements are satisfied, the SDK should enable screening functionality.
**Validates: Requirements 2.5**

### Eye Movement Analysis Properties

**Property 18: Saccade detection**
*For any* sequence of motion coordinates containing saccadic movements, the SDK should identify and classify the saccade events.
**Validates: Requirements 4.1**

**Property 19: Antisaccade pattern analysis**
*For any* eye movement sequence with UI visual events, the SDK should analyze patterns consistent with antisaccadic behavior including directional responses and latencies.
**Validates: Requirements 4.2**

**Property 20: Saccade feature completeness**
*For any* detected saccade, the SDK should compute velocity, amplitude, and duration metrics.
**Validates: Requirements 4.3**

**Property 21: Directional metrics computation**
*For any* session with eye movements, the SDK should compute directional consistency and response timing metrics.
**Validates: Requirements 4.4**

**Property 22: Anomaly score generation**
*For any* completed eye-movement analysis, the SDK should generate an anomaly score.
**Validates: Requirements 4.5**

### Longitudinal Tracking Properties

**Property 23: Session persistence**
*For any* completed session, the SDK should store the session's anonymized data and anomaly score for longitudinal tracking.
**Validates: Requirements 5.1**

**Property 24: Historical comparison**
*For any* user with multiple sessions, the SDK should retrieve historical session data and compare current patterns against the user's baseline.
**Validates: Requirements 5.2**

**Property 25: Multi-session anomaly detection**
*For any* set of sessions, the SDK should correctly identify persistent anomalies that appear across at least three separate sessions.
**Validates: Requirements 5.3**

**Property 26: No premature alerts**
*For any* user with fewer than three sessions, the SDK should not generate a screening alert regardless of anomaly score values.
**Validates: Requirements 5.4, 6.5**

**Property 27: Data retention compliance**
*For any* session data older than 180 days, the SDK should automatically delete the oldest session records.
**Validates: Requirements 5.5**

### Alert Generation Properties

**Property 28: Alert threshold logic**
*For any* user with at least three sessions showing elevated anomaly scores within a 90-day period, the SDK should generate a screening alert.
**Validates: Requirements 6.1**

**Property 29: Non-diagnostic alert content**
*For any* generated screening alert, the message should recommend professional medical consultation but should not contain specific diagnostic terms.
**Validates: Requirements 6.2**

**Property 30: Alert guidance inclusion**
*For any* generated screening alert, the message should include general guidance about seeking medical evaluation.
**Validates: Requirements 6.3**

**Property 31: Alert audit logging**
*For any* generated screening alert, an audit log entry with timestamp and anonymized session identifier should be created.
**Validates: Requirements 8.2**

### Resource Management Properties

**Property 32: Active CPU limits**
*For any* active eye-movement processing session, CPU usage should remain within the configured low-impact thresholds.
**Validates: Requirements 7.2**

**Property 33: Active memory limits**
*For any* active eye-movement processing session, memory usage should remain within the configured limits.
**Validates: Requirements 7.3**

**Property 34: Idle resource reduction**
*For any* SDK instance that is idle between sessions, resource consumption should be at minimal background levels.
**Validates: Requirements 7.4**

### Error Handling Properties

**Property 35: Camera failure graceful degradation**
*For any* camera access failure, the SDK should log the error and disable screening without affecting the host device's primary function.
**Validates: Requirements 12.1**

**Property 36: Lighting failure handling**
*For any* insufficient lighting condition during a session, the SDK should notify the user and gracefully terminate the screening attempt.
**Validates: Requirements 12.2**

**Property 37: Corrupted data resilience**
*For any* corrupted session data encountered during retrieval, the SDK should isolate the corrupted data and continue processing valid sessions.
**Validates: Requirements 12.3**

**Property 38: Storage failure fallback**
*For any* storage failure, the SDK should attempt to save data to an alternate location and log the failure.
**Validates: Requirements 12.4**

**Property 39: Unrecoverable error reset**
*For any* unrecoverable error, the SDK should reset to a safe state and notify the system administrator through the audit log.
**Validates: Requirements 12.5**

### API and Integration Properties

**Property 40: API error descriptiveness**
*For any* API call that fails, the SDK should return descriptive error codes and messages indicating the failure reason.
**Validates: Requirements 9.4**

**Property 41: Callback invocation**
*For any* asynchronous event (consent completion, analysis completion), the SDK should invoke the registered callback mechanisms.
**Validates: Requirements 9.5**

**Property 42: Secure transmission**
*For any* audit log transmission to administrators, the SDK should use secure transport protocols with certificate validation.
**Validates: Requirements 10.4**

### Aggregation and Statistics Properties

**Property 43: Conditional aggregation**
*For any* SDK instance, aggregated statistics should only be generated when explicitly enabled by administrative configuration.
**Validates: Requirements 11.1**

**Property 44: Aggregation content restriction**
*For any* generated aggregated statistics, the data should include only non-identifiable metrics (total sessions, alert rates, average anomaly scores).
**Validates: Requirements 11.2**

**Property 45: K-anonymity enforcement**
*For any* aggregation period with fewer than 10 sessions, the SDK should suppress statistics to prevent potential re-identification.
**Validates: Requirements 11.4**

### AI Framework Properties

**Property 46: Framework selection**
*For any* SDK initialization, the SDK should detect available Edge AI frameworks and select the most appropriate one based on hardware capabilities.
**Validates: Requirements 13.3**

**Property 47: Cross-framework consistency**
*For any* identical input processed by different Edge AI frameworks, the anomaly score calculations should be consistent within acceptable tolerance.
**Validates: Requirements 13.4**

**Property 48: Framework fallback**
*For any* unavailable Edge AI framework, the SDK should log the limitation and attempt to use an alternative framework before disabling screening.
**Validates: Requirements 13.5**

### Diagnostics Properties

**Property 49: Diagnostic report completeness**
*For any* executed diagnostic test, the report should indicate pass or fail status for each hardware requirement.
**Validates: Requirements 14.2**

**Property 50: Diagnostic failure guidance**
*For any* diagnostic test that identifies a failure, the report should provide specific remediation guidance.
**Validates: Requirements 14.3**

### Audit Log Management Properties

**Property 51: Log rotation**
*For any* audit log storage that reaches 1 megabyte, the SDK should archive the oldest entries and maintain only recent logs.
**Validates: Requirements 8.4**

## Error Handling

The SDK implements a comprehensive error handling strategy with the following principles:

### Error Categories

1. **Hardware Errors**: Camera access failures, insufficient lighting, misaligned camera
   - Response: Disable screening, log error, allow host device to continue primary function
   - User notification: Display clear message about hardware limitation

2. **Data Errors**: Corrupted session data, storage failures, encryption errors
   - Response: Isolate corrupted data, attempt fallback storage, continue with valid data
   - User notification: Silent for minor issues, notify administrator for persistent failures

3. **AI Framework Errors**: Model loading failures, inference errors, framework unavailability
   - Response: Attempt alternative framework, disable screening if all frameworks fail
   - User notification: Log technical details, display user-friendly message

4. **Resource Errors**: Insufficient CPU/memory, storage full
   - Response: Reduce processing load, yield to host device, cleanup old data
   - User notification: Silent resource management, notify only if screening must be disabled

5. **Network Errors**: Audit log transmission failures, certificate validation errors
   - Response: Queue logs for retry, use local storage as fallback
   - User notification: Administrator notification for persistent failures

6. **Configuration Errors**: Invalid SDK configuration, missing required parameters
   - Response: Use safe defaults, log configuration issues
   - User notification: Return error during initialization

### Error Recovery Strategies

**Graceful Degradation**: The SDK never crashes the host device. All errors result in either:
- Disabling screening functionality while allowing host device to continue
- Reducing functionality to a safe subset
- Resetting to a known-good state

**Fail-Safe Defaults**: When configuration is invalid or missing:
- Use conservative resource limits
- Enable maximum privacy protections
- Disable optional features (aggregation, statistics export)
- Require explicit consent for all operations

**Retry Logic**: For transient failures:
- Camera access: Retry up to 3 times with exponential backoff
- Storage operations: Attempt alternate storage location
- Network operations: Queue for later retry with exponential backoff

**Error Logging**: All errors are logged with:
- Timestamp and error category
- Detailed technical information for debugging
- No PII or sensitive data in logs
- Severity level (info, warning, error, critical)

### Error Propagation

```typescript
// Error types
enum ErrorCategory {
  Hardware = 'hardware',
  Data = 'data',
  AIFramework = 'ai_framework',
  Resource = 'resource',
  Network = 'network',
  Configuration = 'configuration'
}

interface SDKError {
  category: ErrorCategory;
  code: string;
  message: string;
  details: Record<string, any>;
  timestamp: number;
  recoverable: boolean;
}

// Error handling flow
class ErrorHandler {
  handleError(error: SDKError): ErrorResponse {
    // Log error
    this.auditLogger.logSystemEvent({
      type: 'error',
      category: error.category,
      code: error.code,
      timestamp: error.timestamp
    });
    
    // Determine response
    if (error.recoverable) {
      return this.attemptRecovery(error);
    } else {
      return this.gracefulShutdown(error);
    }
  }
  
  private attemptRecovery(error: SDKError): ErrorResponse {
    switch (error.category) {
      case ErrorCategory.Hardware:
        return this.handleHardwareError(error);
      case ErrorCategory.AIFramework:
        return this.handleFrameworkError(error);
      // ... other categories
    }
  }
  
  private gracefulShutdown(error: SDKError): ErrorResponse {
    // Reset to safe state
    this.sessionManager.terminateAllSessions();
    this.resourceManager.releaseAllResources();
    
    // Notify administrator
    this.notifyAdministrator(error);
    
    return {
      success: false,
      error: error,
      action: 'screening_disabled'
    };
  }
}
```

## Testing Strategy

The Ocular-Path SDK employs a dual testing approach combining unit tests and property-based tests to ensure comprehensive correctness validation.

### Property-Based Testing

Property-based testing is the primary mechanism for validating the correctness properties defined in this document. We will use **fast-check** (for TypeScript/JavaScript implementation) as the property-based testing library.

**Configuration**:
- Each property-based test will run a minimum of 100 iterations
- Tests will use custom generators to create realistic test data
- Each test will be tagged with a comment explicitly referencing the correctness property

**Tagging Format**:
```typescript
// Feature: ocular-path, Property 1: No raw video storage
test('no raw video frames stored after session', () => {
  fc.assert(
    fc.property(sessionGenerator(), (session) => {
      // Test implementation
    }),
    { numRuns: 100 }
  );
});
```

**Custom Generators**:
The test suite will include custom generators for:
- Motion coordinate sequences with realistic eye movement patterns
- Session data with varying anomaly scores
- Hardware capability configurations
- Consent decisions and user interactions
- Error conditions and edge cases

**Property Test Coverage**:
Each of the 51 correctness properties will be implemented as a single property-based test. Properties that are closely related may share generator infrastructure but will remain separate tests for clarity.

### Unit Testing

Unit tests complement property-based tests by validating specific examples, integration points, and concrete scenarios.

**Unit Test Focus Areas**:
- Specific examples demonstrating correct behavior (e.g., consent UI display, API initialization)
- Integration between components (e.g., session manager coordinating with eye tracker)
- Edge cases identified during development
- Regression tests for discovered bugs
- Performance benchmarks for resource usage

**Unit Test Guidelines**:
- Keep unit tests focused and minimal
- Avoid redundancy with property tests
- Use unit tests for scenarios that are difficult to express as properties
- Mock external dependencies (camera, storage) for isolation

### Test Organization

```
tests/
├── unit/
│   ├── hardware/
│   │   ├── camera-hal.test.ts
│   │   └── storage-hal.test.ts
│   ├── tracking/
│   │   ├── eye-tracker.test.ts
│   │   └── saccade-detector.test.ts
│   ├── analysis/
│   │   ├── anomaly-detector.test.ts
│   │   └── longitudinal-tracker.test.ts
│   ├── session/
│   │   ├── session-manager.test.ts
│   │   └── consent-manager.test.ts
│   └── integration/
│       └── sdk-api.test.ts
├── property/
│   ├── privacy-properties.test.ts
│   ├── consent-properties.test.ts
│   ├── hardware-properties.test.ts
│   ├── analysis-properties.test.ts
│   ├── longitudinal-properties.test.ts
│   ├── alert-properties.test.ts
│   ├── resource-properties.test.ts
│   ├── error-properties.test.ts
│   ├── api-properties.test.ts
│   └── diagnostics-properties.test.ts
└── generators/
    ├── session-generators.ts
    ├── motion-generators.ts
    ├── hardware-generators.ts
    └── error-generators.ts
```

### Test Data and Fixtures

**Synthetic Data Generation**:
- Motion coordinate sequences based on published eye-tracking research
- Anomaly patterns derived from neurodegenerative disease literature
- Hardware capability profiles representing real public infrastructure devices

**Privacy in Testing**:
- No real user data in test suites
- All test data is synthetic and anonymized
- Test fixtures do not contain PII

### Continuous Testing

**Pre-commit Hooks**:
- Run fast unit tests (<5 seconds)
- Run linting and type checking

**CI/CD Pipeline**:
- Run full unit test suite
- Run property-based tests with 100 iterations
- Run integration tests
- Measure code coverage (target: >80% for core logic)
- Performance regression tests

**Nightly Builds**:
- Extended property-based testing with 1000 iterations
- Stress testing with resource constraints
- Long-running session simulations

## Deployment Strategy

### Target Platforms

The SDK is designed for deployment on:
1. **ATM Terminals**: Running embedded Linux or Windows
2. **Common Service Centres (CSCs)**: Running Windows or Linux
3. **Aadhaar Enrollment Kiosks**: Running custom Linux distributions
4. **Government Service Terminals**: Various platforms

### Deployment Package

**SDK Distribution**:
```
ocular-path-sdk/
├── lib/
│   ├── ocular-path.js (or .so for native)
│   ├── models/
│   │   ├── eye-tracking-model.tflite
│   │   └── anomaly-detection-model.tflite
│   └── dependencies/
│       ├── tensorflow-lite-runtime
│       └── mediapipe-runtime
├── config/
│   ├── default-config.json
│   └── device-profiles/
│       ├── atm-profile.json
│       ├── csc-profile.json
│       └── kiosk-profile.json
├── docs/
│   ├── integration-guide.md
│   ├── api-reference.md
│   └── compliance-guide.md
└── tools/
    ├── diagnostic-tool
    └── calibration-tool
```

### Installation Process

1. **Pre-installation Checks**:
   - Verify host device meets minimum requirements
   - Check available storage space (>50MB for SDK + models)
   - Verify camera access permissions

2. **SDK Installation**:
   - Copy SDK files to designated location
   - Install Edge AI framework dependencies
   - Configure device-specific settings

3. **Post-installation Validation**:
   - Run diagnostic tool to verify hardware compatibility
   - Perform test session to validate end-to-end functionality
   - Configure resource limits based on device class

### Configuration Management

**Device Profiles**:
Each device class has a pre-configured profile:
```json
{
  "deviceClass": "atm",
  "resourceLimits": {
    "maxCPUPercent": 10,
    "maxMemoryMB": 40,
    "idleCPUPercent": 1
  },
  "aiFramework": "tensorflow-lite",
  "encryptionAlgorithm": "AES-256",
  "retentionDays": 180,
  "alertThresholds": {
    "minSessions": 3,
    "timeWindowDays": 90,
    "anomalyScoreThreshold": 0.7
  },
  "enableAggregation": false
}
```

**Runtime Configuration**:
Administrators can adjust:
- Resource limits based on device performance
- Alert sensitivity thresholds
- Retention periods (within regulatory limits)
- Language preferences
- Aggregation settings (with proper authorization)

### Update and Maintenance

**SDK Updates**:
- Over-the-air updates for SDK code and models
- Backward-compatible configuration format
- Automatic migration of stored data to new formats
- Rollback capability for failed updates

**Model Updates**:
- Periodic updates to AI models based on new research
- A/B testing of new models before full deployment
- Validation that new models maintain consistency with old models

**Monitoring**:
- Aggregate device health metrics (CPU, memory, error rates)
- Alert generation rates for population health insights
- SDK version distribution across deployment
- Hardware compatibility statistics

### Regulatory Compliance in Deployment

**DPDP Act Compliance**:
- Data minimization: Only essential data collected and stored
- Purpose limitation: Data used only for screening
- Storage limitation: 180-day retention with automatic deletion
- Security safeguards: Encryption, access controls, audit logs

**CDSCO Class B Compliance**:
- Clear labeling as screening tool, not diagnostic device
- User instructions in multiple languages
- Adverse event reporting mechanism
- Post-market surveillance through aggregated statistics

**Deployment Documentation**:
- Compliance checklist for each deployment site
- Privacy impact assessment template
- Incident response procedures
- Regular compliance audit procedures

## Privacy Safeguards

### Privacy by Design Principles

1. **Data Minimization**: Only collect motion coordinates, never raw video
2. **Purpose Limitation**: Data used solely for neurological screening
3. **Storage Limitation**: Automatic deletion after 180 days
4. **Anonymization**: Cryptographically secure session IDs, no linkage to user identity
5. **Encryption**: Industry-standard encryption for all stored data
6. **Access Control**: Strict API access controls for administrators
7. **Transparency**: Clear consent process with multi-language support
8. **User Control**: Explicit opt-in required, easy to decline

### Data Flow Privacy Analysis

**Data Collection**:
- Input: Video frames from camera (temporary, in-memory only)
- Processing: Extract motion coordinates (x, y positions over time)
- Output: Anonymized motion coordinates (no video frames stored)

**Data Storage**:
- Session data: Encrypted, anonymized, no PII
- Audit logs: Encrypted, no biometric data, no PII
- Configuration: Encrypted, device-specific settings

**Data Transmission**:
- No video data transmitted
- Audit logs transmitted over TLS with certificate validation
- Aggregated statistics (when enabled) contain no individual data

**Data Deletion**:
- Automatic deletion after retention period
- Secure overwrite before storage release
- User can request deletion through host device administrator

### Threat Model and Mitigations

**Threat 1: Video interception**
- Mitigation: No video storage or transmission, only motion coordinates

**Threat 2: Re-identification from motion coordinates**
- Mitigation: Cryptographically secure session IDs, separation from user IDs, k-anonymity in aggregation

**Threat 3: Storage compromise**
- Mitigation: Encryption at rest, no PII in stored data, secure deletion

**Threat 4: Network interception**
- Mitigation: TLS with certificate validation, no sensitive data transmitted

**Threat 5: Unauthorized access to audit logs**
- Mitigation: Access controls, encryption, no PII in logs

**Threat 6: Inference attacks on aggregated data**
- Mitigation: K-anonymity (minimum 10 sessions), suppression of small groups, no individual data in aggregates

## Future Enhancements

### Phase 2 Enhancements (6-12 months)

1. **Additional Biomarkers**:
   - Pupil dilation patterns
   - Blink rate and duration analysis
   - Smooth pursuit eye movements
   - Fixation stability metrics

2. **Enhanced AI Models**:
   - Multi-modal models combining multiple eye-movement features
   - Transfer learning from clinical eye-tracking datasets
   - Personalized baseline adaptation over time

3. **Expanded Device Support**:
   - Mobile devices (smartphones, tablets)
   - Public kiosks with varying camera configurations
   - Telemedicine terminals

4. **Improved User Experience**:
   - Real-time feedback on tracking quality
   - Gamified calibration process
   - Progress tracking for users across sessions

### Phase 3 Enhancements (12-24 months)

1. **Clinical Validation**:
   - Prospective studies with neurologist validation
   - Sensitivity and specificity measurements
   - Comparison with clinical-grade eye trackers

2. **Integration with Health Records**:
   - Secure integration with Ayushman Bharat Digital Mission (ABDM)
   - Interoperability with electronic health records
   - Longitudinal health tracking

3. **Advanced Analytics**:
   - Population-level trend analysis
   - Geographic distribution of screening alerts
   - Correlation with other health indicators

4. **Regulatory Advancement**:
   - Pursue higher CDSCO classification if clinical validation supports
   - International regulatory approvals (CE marking, FDA)
   - Integration with national health screening programs

### Research Directions

1. **Explainable AI**: Develop interpretable models that can explain why an alert was generated
2. **Federated Learning**: Train models across devices without centralizing data
3. **Multi-disease Screening**: Expand to other conditions with eye-movement biomarkers (e.g., concussion, ADHD)
4. **Accessibility**: Adapt for users with visual impairments or other disabilities

## Conclusion

The Ocular-Path SDK represents a privacy-first, edge-native approach to neurological screening for underserved populations. By leveraging existing public infrastructure and passive eye-movement analysis, the system provides accessible early screening without requiring specialized equipment or clinical expertise.

The design prioritizes:
- **Privacy**: No video storage, encryption, anonymization, minimal data collection
- **Accessibility**: Integration into existing infrastructure, multi-language support, low resource footprint
- **Safety**: Screening-level sensitivity, no diagnosis, clear user guidance
- **Compliance**: DPDP Act and CDSCO alignment, audit logging, regulatory safeguards
- **Correctness**: 51 formally specified properties validated through property-based testing

The modular architecture enables future enhancements while maintaining backward compatibility and regulatory compliance. The comprehensive testing strategy ensures correctness across all valid inputs and scenarios.
