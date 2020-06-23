Project **LibTracking** generate `LibTracking.lib` and `LibTracking.dll`, functions for tracking and check parking position empty;

Header define as follow:

## Park State

`Park`에는 3가지 상태 `empty, parking, parking_invisible`가 있습니다.

## Tracker에서 주차영역조회
`TrackerViewParks` 함수를 호출할때 Park영역을 순차조회하는 람다 함수를 인자로 넣어줄 수 있습니다.
`TrackerParks` 는 해당 Tracker의 저장된 주차영역을 `const std::vector<Park>&` 형태로 제공합니다.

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

public:
    bool isEmpty() {
        return this->state == State::empty;
    }
    bool isParking() {
        return this->state >= State::parking;
    }
    bool isVisible() {
        return this->state == State::parking;
    }
    bool isParkingInvisible() {
        return this->state == State::parking_invisible;
    }
};

class LIB_TRACKING Tracker;

extern "C" LIB_TRACKING Tracker* _stdcall TrackerInit(int width, int height);
extern "C" LIB_TRACKING long _stdcall TrackerRelease(Tracker* AHandle);
extern "C" LIB_TRACKING long _stdcall TrackerSetParam(Tracker* AHandle, int width, int height,
                                                      float sigma_l = 0.f, float sigma_h = .5f,
                                                      float sigma_iou = .5f, size_t t_min = 5, size_t dist_min = 30);

extern "C" LIB_TRACKING long _stdcall TrackerUpdate(Tracker* AHandle, const std::vector<Box>& boxes);

extern "C" LIB_TRACKING long _stdcall TrackerClearTracking(Tracker* AHandle);
extern "C" LIB_TRACKING long _stdcall TrackerClearParking(Tracker* AHandle);
extern "C" LIB_TRACKING long _stdcall TrackerSetParking(Tracker* AHandle, const std::vector<Park>& parks);
extern "C" LIB_TRACKING long _stdcall TrackerAddParking(Tracker* AHandle, float x, float y, float x2, float y2,
                                                        Park::State state = Park::State::empty);

extern "C" LIB_TRACKING long _stdcall TrackerViewParks(Tracker* AHandle, const std::function<void(Park&)>& f);
extern "C" LIB_TRACKING const std::vector<Park>& _stdcall TrackerParks(Tracker* AHandle);
extern "C" LIB_TRACKING long _stdcall TrackerViewTracks(Tracker* AHandle, const std::function<void(Track&)>& f);
extern "C" LIB_TRACKING const std::vector<Track*>& _stdcall TrackerTracks(Tracker* AHandle);
```