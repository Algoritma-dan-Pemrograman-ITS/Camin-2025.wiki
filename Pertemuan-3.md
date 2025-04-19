* Integrasi AI dengan Web Application
## 1. Dapetin Gemini API Key

1. Buka situs **[[ai.dev](https://ai.dev/)](https://ai.dev)**
2. Klik tombol **"Get API KEY"**
3. Buat API key baru dengan klik **"Create API Key"**
4. Copy API key-nya
5. Tambahkan di file `.env` project kamu:
   ```dotenv
   GEMINI_API_KEY=masukin_api_key_kamu_di_sini
   ```

---

## 2. Buat Livewire Component untuk Chat

Jalankan perintah ini di terminal:

```bash
php artisan make:livewire Chat
```

Perintah di atas akan bikin file baru:

```
app/Livewire/Chat.php
```

---

## 3. Isi File `app/Livewire/Chat.php`

Ganti kontennya jadi kayak gini:

```php
<?php

namespace App\Livewire;

use Livewire\Component;
use Illuminate\Support\Facades\Http;

class Chat extends Component
{
    public $message = '';
    public $messages = [];

    public function sendMessage()
    {
        if (empty(\$this->message)) {
            return;
        }

        // Tambahin pesan user
        \$this->messages[] = [
            'content' => \$this->message,
            'isUser' => true
        ];

        try {
            \$apiKey = env('GEMINI_API_KEY');
            \$response = Http::post(
                "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key={\$apiKey}",
                [
                    'contents' => [
                        [
                            'parts' => [
                                ['text' => \$this->message]
                            ]
                        ]
                    ]
                ]
            );

            if (\$response->successful()) {
                \$botResponse = \$response->json()['candidates'][0]['content']['parts'][0]['text'] ?? 'No response';
                \$this->messages[] = [
                    'content' => \$botResponse,
                    'isUser' => false
                ];
            } else {
                \$this->messages[] = [
                    'content' => 'Sorry, I encountered an error. Please try again.',
                    'isUser' => false
                ];
            }
        } catch (\Exception \$e) {
            \$this->messages[] = [
                'content' => 'Sorry, I encountered an error. Please try again.',
                'isUser' => false
            ];
        }

        // Reset input
        \$this->message = '';
    }

    public function render()
    {
        return view('livewire.chat');
    }
}
```

---

## 4. Buat View `resources/views/livewire/chat.blade.php`

Isi file `chat.blade.php` dengan kode berikut:

```blade
<div class="flex h-full w-full flex-1 flex-col gap-4 rounded-xl">
    <!-- Chat Container -->
    <div class="flex h-[600px] flex-col rounded-xl border border-neutral-200 dark:border-neutral-700">
        <!-- Chat Messages Area -->
        <div id="chat-messages" class="flex-1 overflow-y-auto p-4 space-y-4" wire:poll.visible>
            <!-- Welcome Message -->
            <div class="flex items-start space-x-3">
                <div class="flex-shrink-0">
                    <div class="h-8 w-8 rounded-full bg-blue-500 flex items-center justify-center">
                        <svg class="h-5 w-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                d="M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z" />
                        </svg>
                    </div>
                </div>
                <div class="rounded-lg bg-gray-100 dark:bg-neutral-800 p-3 max-w-[80%]">
                    <p class="text-sm">Hello! How can I help you today?</p>
                </div>
            </div>

            <!-- Chat Messages -->
            @foreach(\$messages as \$msg)
                <div class="flex items-start {{ \$msg['isUser'] ? 'justify-end' : '' }} space-x-3">
                    @if(!\$msg['isUser'])
                        <div class="flex-shrink-0">
                            <div class="h-8 w-8 rounded-full bg-blue-500 flex items-center justify-center">
                                <svg class="h-5 w-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                        d="M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z" />
                                </svg>
                            </div>
                        </div>
                    @endif
                    <div class="rounded-lg {{ \$msg['isUser'] ? 'bg-blue-500' : 'bg-gray-100 dark:bg-neutral-800' }} p-3 max-w-[80%]">
                        <p class="text-sm {{ \$msg['isUser'] ? 'text-white' : '' }}">{{ \$msg['content'] }}</p>
                    </div>
                </div>
            @endforeach
        </div>

        <!-- Chat Input Area -->
        <div class="border-t border-neutral-200 dark:border-neutral-700 p-4">
            <form wire:submit="sendMessage" class="flex space-x-4">
                <input type="text" wire:model="message"
                    class="flex-1 rounded-lg border border-neutral-200 dark:border-neutral-700 bg-white dark:bg-neutral-800 px-4 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
                    placeholder="Type your message...">
                <button type="submit"
                    class="rounded-lg bg-blue-500 px-4 py-2 text-sm text-white hover:bg-blue-600 focus:outline-none focus:ring-2 focus:ring-blue-500">
                    Send
                </button>
            </form>
        </div>
    </div>
</div>

@push('scripts')
<script>
    // Auto-scroll to bottom when new messages arrive
    Livewire.on('messageAdded', () => {
        const chatMessages = document.getElementById('chat-messages');
        chatMessages.scrollTop = chatMessages.scrollHeight;
    });
</script>
@endpush
```

---

## 5. Panggil di Dashboard

Tambah Livewire component di `resources/views/dashboard.blade.php`:

```blade
<x-layouts.app :title="__('Dashboard')">
    <livewire:chat />
</x-layouts.app>
```

---