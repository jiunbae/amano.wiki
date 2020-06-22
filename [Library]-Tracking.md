Project **LibTracking** generate `LibTracking.lib` and `LibTracking.dll`, functions for tracking and check parking position empty;

Header define as follow:

```

#ifdef BUILD_DLL
    #define LIB_TRACKING __declspec(dllexport)
#else
    #define LIB_TRACKING __declspec(dllimport)
#endif

struct LIB_TRACKING Track {
    size_t id;
    std::vector<Box> boxes;
    size_t start;
    float score;
};

struct LIB_TRACKING Park {
    float x, y, x2, y2;
    enum class State {
        empty, parking, parking_invisible,
    } state;
};

class LIB_TRACKING Tracker {
public:
    int width, height;

    float sigma_l, sigma_h, sigma_iou;
    size_t t_min, frame_count, track_count;
    float iou_thresh = .5f;
    float iou_min_thresh = .1f;

    std::vector<Track*> track_active, track_update, track_finish;
    std::vector<Park> parking;
    ...
};

extern "C" LIB_TRACKING Tracker * _stdcall TrackerInit(int width, int height);
extern "C" LIB_TRACKING Tracker * _stdcall TrackerInit(int width, int height,
                                                       float sigma_l = 0.f, float sigma_h = .5f,
                                                       float sigma_iou = .5f, size_t t_min = 25);
extern "C" LIB_TRACKING Tracker * _stdcall TrackerInit(int width, int height,
                                                       std::vector<Park> parkings);
extern "C" LIB_TRACKING Tracker * _stdcall TrackerInit(int width, int height,
                                                       std::vector<Park> parkings,
                                                       float sigma_l = 0.f, float sigma_h = .5f,
                                                       float sigma_iou = .5f, size_t t_min = 25);
extern "C" LIB_TRACKING long _stdcall TrackerRelease(Tracker * AHandle);

extern "C" LIB_TRACKING long _stdcall TrackerView(Tracker * AHandle, const std::function<void(const Park&)>& f);

```