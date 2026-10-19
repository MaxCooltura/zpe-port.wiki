## Konwersja MP4 do HLS

Aby wideo mogło być strumieniowane, musi zostać podzielone na małe fragmenty (`.ts`) oraz posiadać plik indeksu (`.m3u8`). Plik wideo w formacie `MP4` można przekonwertować do `HLS` przy użyciu `FFmpeg`:
```bash
mkdir -p hls
ffmpeg -i input.mp4 \   # Plik źródłowy
  -c:v h264 -profile:v main -level 4.0 -crf 20 -preset veryfast \   # Definicja profilu, poziomu kodowania, jakości
  -c:a aac -b:a 128k -ac 2 \   # Kodowanie dźwięku do ACC
  -f hls \   # Format wyjściowy
  -hls_time 6 \   # Długość segmentu w sekundach
  -hls_playlist_type vod \
  -hls_segment_filename "hls/seg_%03d.ts" \   # Wzór nazewnictwa plików wideo
  hls/master.m3u8   # Główny plik indeksu
```
## Implementacja w Vanilla TypeScript
Strumieniowanie HLS w przeglądarkach działa na dwa sposoby:
1. **Natywnie:** Safari (macOS/iOS) obsługuje `.m3u8` bezpośrednio w tagu `<video>`.
2. **MSE (Media Source Extensions):** Chrome, Firefox i Edge wymagają biblioteki (np. `hls.js`), aby "przetłumaczyć" segmenty HLS na format zrozumiały dla przeglądarki.

### Instalacja bibliotek
W folderze projektu zainstaluj bibliotekę `hls.js`:
```bash
npm install hls.js
```

### Ładowanie źródła HLS
Poniższy kod demonstruje bezpieczne ładowanie źródła HLS z wykorzystaniem Native DOM API:
```ts
import Hls, { HlsConfig, ErrorData } from 'hls.js';

class HLSStreamer {
    private hls: Hls | null = null;
    private readonly videoElement: HTMLVideoElement;

    constructor(videoElement: HTMLVideoElement) {
        this.videoElement = videoElement;
    }

    // Główna metoda inicjalizująca strumień
    public load(url: string): void {
        this.destroy();

        if (Hls.isSupported()) this.setupHlsJs(url);
        else if (this.videoElement.canPlayType('application/vnd.apple.mpegurl')) this.setupNative(url);
        else console.error("HLS is not supported in this browser.");
    }

    // Inicjalizacja dla MSE
    private setupHlsJs(url: string): void {
        const config: Partial<HlsConfig> = {
            // Przykładowa konfiguracja
            enableWorker: true,
            lowLatencyMode: true,
            backBufferLength: 60
        };

        this.hls = new Hls(config);
        this.hls.attachMedia(this.videoElement);
        
        this.hls.on(Hls.Events.MEDIA_ATTACHED, () => {
            this.hls?.loadSource(url);
        });

        this.hls.on(Hls.Events.ERROR, (_event, data: ErrorData) => {
            if (data.fatal) {
                this.handleFatalError(data);
            }
        });
    }

    // Inicjalizacja dla Safari
    private setupNative(url: string): void {
        this.videoElement.src = url;
        this.videoElement.onerror = () => {
            console.error("Native Video Error:", this.videoElement.error);
        };
    }

    private handleFatalError(data: ErrorData): void {
        if (!this.hls) return;

        switch (data.type) {
            case Hls.ErrorTypes.NETWORK_ERROR:
                console.warn("Network error - retrying...");
                this.hls.startLoad();
                break;
            case Hls.ErrorTypes.MEDIA_ERROR:
                console.warn("Media error - recovering...");
                this.hls.recoverMediaError();
                break;
            default:
                console.error("Unrecoverable error - destroying player");
                this.destroy();
                break;
        }
    }

    public destroy(): void {
        if (this.hls) {
            this.hls.destroy();
            this.hls = null;
        }
        this.videoElement.src = "";
        this.videoElement.removeAttribute("src");
        this.videoElement.load(); // Wymusza zwolnienie zasobów przez przeglądarkę
    }
}
```
**Przykład użycia:**
```ts
const video = document.createElement('video');
video.controls = true;
video.width = 640;
video.height = 480;

const streamer = new HLSStreamer(video);
streamer.load('hls/master.m3u8'); // Ścieżka do głównego pliku indeksu

// Dodanie elementu do drzewa DOM
container.appendChild(video);
```