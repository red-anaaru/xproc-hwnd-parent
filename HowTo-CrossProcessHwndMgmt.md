# Cross-Process Window Parenting: A Deep Dive into Windows HWND Management

## Introduction

This blog post explores cross-process window management in Windows, showing how to create parent-child window relationships between processes running at different trust levels. We'll examine a practical implementation that spawns a sandboxed child process and establishes seamless window hierarchies across security boundaries.

## The Architecture Overview

Our application implements a parent-child process architecture where:
- **Parent Process**: Creates the main window and spawns a child process
- **Child Process**: Creates a follower window and registers it with the parent
- **Cross-Process Communication**: Uses Windows messages to coordinate window relationships

```
┌─────────────────────────────────────────────────────────────────┐
│                    PROCESS ARCHITECTURE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────┐     spawn      ┌─────────────────────┐ │
│  │   PARENT PROCESS    │ ──────────────►│   CHILD PROCESS     │ │
│  │                     │                │                     │ │
│  │ ┌─────────────────┐ │                │ ┌─────────────────┐ │ │
│  │ │   Main Window   │ │                │ │ Follower Window │ │ │
│  │ │                 │ │                │ │                 │ │ │
│  │ │ ┌─────────────┐ │ │ ◄──SetParent── │ │                 │ │ │
│  │ │ │  Follower   │ │ │                │ └─────────────────┘ │ │
│  │ │ │  (Child)    │ │ │                │                     │ │
│  │ │ └─────────────┘ │ │                │                     │ │
│  │ └─────────────────┘ │                │                     │ │
│  └─────────────────────┘                └─────────────────────┘ │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Process Flow and Lifecycle

### 1. Application Startup

The application begins with command-line argument parsing to determine its role:

```cpp
bool isChildProcess = CheckChildProcessParam();

if (isChildProcess) {
    // Child process: Create follower window
    return RunChildProcess(hInstance);
} else {
    // Parent process: Create main window and spawn child
    return RunParentProcess(hInstance, nCmdShow);
}
```

### 2. Parent Process Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    PARENT PROCESS FLOW                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  START                                                          │
│    │                                                            │
│    ▼                                                            │
│  ┌─────────────────────┐                                        │
│  │ Register Window     │                                        │
│  │ Class               │                                        │
│  └─────────────────────┘                                        │
│    │                                                            │
│    ▼                                                            │
│  ┌─────────────────────┐                                        │
│  │ Create Main Window  │                                        │
│  │ (300x200 pixels)    │                                        │
│  └─────────────────────┘                                        │
│    │                                                            │
│    ▼                                                            │
│  ┌─────────────────────┐                                        │
│  │ Configure Message   │                                        │
│  │ Filter for          │                                        │
│  │ WM_REGISTER_FOLLOWER│                                        │
│  └─────────────────────┘                                        │
│    │                                                            │
│    ▼                                                            │
│  ┌─────────────────────┐                                        │
│  │ Show Main Window    │                                        │
│  └─────────────────────┘                                        │
│    │                                                            │
│    ▼                                                            │
│  ┌─────────────────────┐                                        │
│  │ Spawn Child Process │                                        │
│  │ (Normal or App      │                                        │
│  │  Container)         │                                        │
│  └─────────────────────┘                                        │
│    │                                                            │
│    ▼                                                            │
│  ┌─────────────────────┐                                        │
│  │ Enter Message Loop  │                                        │
│  │ Wait for            │                                        │
│  │ WM_REGISTER_FOLLOWER│                                        │
│  └─────────────────────┘                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3. Child Process Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    CHILD PROCESS FLOW                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  START (--child parameter)                                      │
│    │                                                            │
│    ▼                                                            │
│  ┌─────────────────────┐                                        │
│  │ Register Follower   │                                        │
│  │ Window Class        │                                        │
│  └─────────────────────┘                                        │
│    │                                                            │
│    ▼                                                            │
│  ┌─────────────────────┐                                        │
│  │ Create Follower     │                                        │
│  │ Window (294x194)    │                                        │
│  └─────────────────────┘                                        │
│    │                                                            │
│    ▼                                                            │
│  ┌─────────────────────┐                                        │
│  │ Show Follower       │                                        │
│  │ Window              │                                        │
│  └─────────────────────┘                                        │
│    │                                                            │
│    ▼                                                            │
│  ┌─────────────────────┐                                        │
│  │ Find Main Window    │                                        │
│  │ by Class Name       │                                        │
│  └─────────────────────┘                                        │
│    │                                                            │
│    ▼                                                            │
│  ┌─────────────────────┐                                        │
│  │ Send                │                                        │
│  │ WM_REGISTER_FOLLOWER│                                        │
│  │ to Parent           │                                        │
│  └─────────────────────┘                                        │
│    │                                                            │
│    ▼                                                            │
│  ┌─────────────────────┐                                        │
│  │ Enter Message Loop  │                                        │
│  │ (Keep Process Alive)│                                        │
│  └─────────────────────┘                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## The Magic: Cross-Process Window Parenting

The most fascinating part of this implementation is how it establishes a parent-child window relationship across process boundaries. Here's the step-by-step breakdown:

### Step 1: Message Communication

```
┌─────────────────────────────────────────────────────────────────┐
│                  CROSS-PROCESS MESSAGE FLOW                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  CHILD PROCESS                        PARENT PROCESS            │
│                                                                 │
│  ┌─────────────────┐                  ┌─────────────────┐       │
│  │ Follower Window │                  │   Main Window   │       │
│  │                 │                  │                 │       │
│  │     HWND:       │  SendMessage()   │                 │       │
│  │    0x12345678   │ ────────────────►│  Receives       │       │
│  │                 │ WM_REGISTER_     │  HWND via       │       │
│  │                 │ FOLLOWER         │  wParam         │       │
│  └─────────────────┘                  └─────────────────┘       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Step 2: SetParent Operation

Once the parent receives the follower window handle, it performs the critical `SetParent` operation:

```cpp
// Modify the follower window to be a child window
LONG_PTR styles = GetWindowLongPtr(followerHwnd, GWL_STYLE);
styles |= WS_CHILD;  // Add WS_CHILD flag
styles &= ~WS_POPUP; // Remove WS_POPUP flag
SetWindowLongPtr(followerHwnd, GWL_STYLE, styles);

// Set the parent of the follower window
HWND previousParent = SetParent(followerHwnd, hwnd);
```

### Step 3: Visual Result

```
┌───────────────────────────────────────────────────────────────┐
│                      VISUAL HIERARCHY                         │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ MAIN WINDOW (Parent Process)                            │  │
│  │ ┌─────────────────────────────────────────────────────┐ │  │
│  │ │ Title Bar: "Main Window"                            │ │  │
│  │ └─────────────────────────────────────────────────────┘ │  │
│  │                                                         │  │
│  │ ┌─────────────────────────────────────────────────────┐ │  │
│  │ │ FOLLOWER WINDOW (Child Process, but child HWND)     │ │  │
│  │ │                                                     │ │  │
│  │ │  ┌─────────────────────────────────────────────┐    │ │  │
│  │ │  │ Light Blue Background                       │    │ │  │
│  │ │  │ Blue Border                                 │    │ │  │
│  │ │  │                                             │    │ │  │
│  │ │  │ "Follower Window                            │    │ │  │
│  │ │  │  I follow the main window!"                 │    │ │  │
│  │ │  │                                             │    │ │  │
│  │ │  └─────────────────────────────────────────────┘    │ │  │
│  │ └─────────────────────────────────────────────────────┘ │  │
│  │                                                         │  │
│  │ "Main Window                                            │  │
│  │  Move or resize me!"                                    │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

## Security Features: App Container Support

The implementation includes advanced security features through Windows App Container technology:

```cpp
bool SpawnChildProcessInAppContainer() {
    // Create isolated security context
    HRESULT hr = CreateAppContainerProfile(
        g_appContainerName,
        L"Window Follower App Container",
        L"Low trust container for follower window",
        NULL, 0, &appContainerSid
    );
    
    // Configure security capabilities
    securityCapabilities.AppContainerSid = appContainerSid;
    securityCapabilities.Capabilities = NULL;
    securityCapabilities.CapabilityCount = 0;
}
```

### App Container Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                   SECURITY BOUNDARIES                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────┐                                        │
│  │   PARENT PROCESS    │                                        │
│  │   (Full Trust)      │                                        │
│  │                     │                                        │
│  │ ┌─────────────────┐ │                                        │
│  │ │   Main Window   │ │                                        │
│  │ │                 │ │                                        │
│  │ └─────────────────┘ │                                        │
│  └─────────────────────┘                                        │
│            │                                                    │
│            │ spawn with                                         │
│            │ restricted                                         │
│            │ permissions                                        │
│            ▼                                                    │
│  ┌─────────────────────┐                                        │
│  │   CHILD PROCESS     │                                        │
│  │   (App Container)   │                                        │
│  │   ┌─────────────┐   │                                        │
│  │   │ Limited     │   │                                        │
│  │   │ File Access │   │                                        │
│  │   └─────────────┘   │                                        │
│  │   ┌─────────────┐   │                                        │
│  │   │ Limited     │   │                                        │
│  │   │ Network     │   │                                        │
│  │   │ Access      │   │                                        │
│  │   └─────────────┘   │                                        │
│  │                     │                                        │
│  │ ┌─────────────────┐ │                                        │
│  │ │ Follower Window │ │                                        │
│  │ │                 │ │                                        │
│  │ └─────────────────┘ │                                        │
│  └─────────────────────┘                                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Window Event Handling

The implementation includes sophisticated window event handling to maintain the parent-child relationship:

### Resize Synchronization

```cpp
case WM_SIZE:
{
    if (g_hwndFollowerInChild != NULL && wParam != SIZE_MINIMIZED) {
        RECT clientRect;
        GetClientRect(hwnd, &clientRect);
        
        // Resize follower to match client area with offsets
        SetWindowPos(g_hwndFollowerInChild, HWND_TOP,
            3, 3,  // Position offset
            clientRect.right - 6, clientRect.bottom - 6,  // Size
            SWP_NOACTIVATE | SWP_SHOWWINDOW);
    }
}
```

### Event Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    WINDOW EVENT FLOW                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  USER ACTION          MAIN WINDOW         FOLLOWER WINDOW       │
│                                                                 │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────┐      │
│  │ Resize      │────► │ WM_SIZE     │────► │ SetWindowPos│      │
│  │ Window      │      │ Handler     │      │ Update      │      │
│  └─────────────┘      └─────────────┘      └─────────────┘      │
│                                                                 │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────┐      │
│  │ Move        │────► │ WM_MOVE     │────► │ Refresh     │      │
│  │ Window      │      │ Handler     │      │ Display     │      │
│  └─────────────┘      └─────────────┘      └─────────────┘      │
│                                                                 │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────┐      │
│  │ Close       │────► │ WM_DESTROY  │────► │ Terminate   │      │
│  │ Window      │      │ Handler     │      │ Child Proc  │      │
│  └─────────────┘      └─────────────┘      └─────────────┘      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Process Cleanup and Lifecycle Management

The application implements robust cleanup mechanisms:

```cpp
void TerminateChildProcess() {
    if (g_hChildProcess != NULL) {
        // Graceful shutdown attempt
        PostMessage(g_hwndFollowerInChild, WM_CLOSE, 0, 0);
        
        // Wait for graceful exit
        DWORD waitResult = WaitForSingleObject(g_hChildProcess, 2000);
        
        if (waitResult == WAIT_TIMEOUT) {
            // Force terminate if needed
            TerminateProcess(g_hChildProcess, 0);
        }
        
        CloseHandle(g_hChildProcess);
    }
}
```

### Cleanup Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    CLEANUP SEQUENCE                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  PARENT WINDOW CLOSES                                           │
│           │                                                     │
│           ▼                                                     │
│  ┌─────────────────────┐                                        │
│  │ WM_DESTROY Handler  │                                        │
│  │ Called              │                                        │
│  └─────────────────────┘                                        │
│           │                                                     │
│           ▼                                                     │
│  ┌─────────────────────┐                                        │
│  │ Send WM_CLOSE to    │                                        │
│  │ Follower Window     │                                        │
│  └─────────────────────┘                                        │
│           │                                                     │
│           ▼                                                     │
│  ┌─────────────────────┐      Wait 2s     ┌─────────────────┐   │
│  │ Wait for Child      │ ─────────────────►│ Graceful Exit  │   │
│  │ Process Exit        │                  │ Successful      │   │
│  └─────────────────────┘                  └─────────────────┘   │
│           │                                                     │
│           │ Timeout                                             │
│           ▼                                                     │
│  ┌─────────────────────┐                                        │
│  │ Force Terminate     │                                        │
│  │ Child Process       │                                        │
│  └─────────────────────┘                                        │
│           │                                                     │
│           ▼                                                     │
│  ┌─────────────────────┐                                        │
│  │ Cleanup App         │                                        │
│  │ Container Profile   │                                        │
│  └─────────────────────┘                                        │
│           │                                                     │
│           ▼                                                     │
│          END                                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Command Line Interface

The application supports various command-line options:

- **No parameters**: Run as parent process (normal child spawning)
- **`--child`**: Run as child process
- **`--launch_child_ac`**: Run as parent with App Container child
- **`--verbose`**: Enable detailed debug logging

### Usage Examples

```bash
# Normal parent-child operation
xproc-hwnd-tracker.exe

# Parent with App Container child (enhanced security)
xproc-hwnd-tracker.exe --launch_child_ac

# Enable verbose logging
xproc-hwnd-tracker.exe --verbose

# Child process (automatically spawned)
xproc-hwnd-tracker.exe --child
```

## Technical Challenges and Solutions

### Challenge 1: Cross-Process Message Filtering

**Problem**: Windows security prevents low-integrity processes from sending messages to higher-integrity processes.

**Solution**: Use `ChangeWindowMessageFilterEx` to explicitly allow the custom message:

```cpp
ChangeWindowMessageFilterEx(g_hwndMain, WM_REGISTER_FOLLOWER, MSGFLT_ALLOW, nullptr);
```

### Challenge 2: Deadlock Prevention

**Problem**: `SetParent` calls can cause deadlocks in cross-process scenarios.

**Solution**: Use `SendMessageCallback` instead of `SendMessage` and maintain active message pumping:

```cpp
SendMessageCallback(mainHwnd, WM_REGISTER_FOLLOWER, 
                   (WPARAM)g_hwndFollower, 0, nullptr, 0);
```

### Challenge 3: Window Style Compatibility

**Problem**: Popup windows cannot become child windows without style changes.

**Solution**: Modify window styles before calling `SetParent`:

```cpp
LONG_PTR styles = GetWindowLongPtr(followerHwnd, GWL_STYLE);
styles |= WS_CHILD;   // Add child style
styles &= ~WS_POPUP;  // Remove popup style
SetWindowLongPtr(followerHwnd, GWL_STYLE, styles);
```

## Conclusion

This implementation demonstrates several advanced Windows programming concepts:

1. **Cross-Process Communication**: Using Windows messages to coordinate between processes
2. **Window Hierarchy Management**: Creating parent-child relationships across process boundaries
3. **Security Isolation**: Leveraging App Containers for enhanced security
4. **Event Synchronization**: Maintaining visual consistency through window event handling
5. **Resource Management**: Proper cleanup and process lifecycle management

The result is a robust, secure system that allows windows from different processes to work together seamlessly, opening up possibilities for plugin architectures, sandboxed components, and secure multi-process applications.

Whether you're building a plugin system, implementing security boundaries, or just exploring Windows internals, this pattern provides a solid foundation for cross-process window management in Windows applications.

---

*This implementation showcases the power and flexibility of the Windows API while demonstrating best practices for security, resource management, and cross-process communication.*