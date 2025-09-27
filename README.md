import React, { useState, useCallback, useRef, useEffect } from 'react';
import { read, utils } from 'xlsx';
import { Header } from './components/Header';
import { Settings } from './components/Settings';
import { DataTable } from './components/DataTable';
import { Status, TextRow, Voice } from './types';
import { VOICES } from './constants';
import { ttsService } from './services/ttsService';

const App: React.FC = () => {
  const [rows, setRows] = useState<TextRow[]>([]);
  const [selectedVoiceId, setSelectedVoiceId] = useState<string>(VOICES[0].id);
  const [isProcessing, setIsProcessing] = useState<boolean>(false);
  const [clonedVoice, setClonedVoice] = useState<Voice | null>(null);
  
  const fileInputRef = useRef<HTMLInputElement>(null);
  const mp3InputRef = useRef<HTMLInputElement>(null);

  useEffect(() => {
    // Pre-load voices for the browser's speech synthesis engine
    ttsService.getVoices();
  }, []);

  const handleImportExcel = useCallback((event: React.ChangeEvent<HTMLInputElement>) => {
    const file = event.target.files?.[0];
    if (!file) return;

    const reader = new FileReader();
    reader.onload = (e) => {
      const data = new Uint8Array(e.target?.result as ArrayBuffer);
      const workbook = read(data, { type: 'array' });
      const sheetName = workbook.SheetNames[0];
      const worksheet = workbook.Sheets[sheetName];
      const json = utils.sheet_to_json<any>(worksheet, { header: 1 });
      
      const newRows: TextRow[] = json
        .slice(1) // skip header row
        .map((row, index) => ({
          id: rows.length + index + 1,
          output: `audio_${rows.length + index + 1}`,
          timing: '00:00',
          content: row[0] || '',
          status: Status.PENDING,
          speed: 1,
          audioUrl: undefined,
        }))
        .filter(row => row.content.trim() !== '');

      setRows(prevRows => [...prevRows, ...newRows]);
    };
    reader.readAsArrayBuffer(file);
    event.target.value = ''; // Reset file input
  }, [rows.length]);

  const triggerImport = useCallback(() => {
    fileInputRef.current?.click();
  }, []);

  const handleImportMp3 = useCallback((event: React.ChangeEvent<HTMLInputElement>) => {
    const file = event.target.files?.[0];
    if (!file) return;

    const newClonedVoice: Voice = {
      id: 'cloned-voice',
      name: `Cloned (${file.name})`,
      lang: 'auto', // Special identifier for cloned voice
    };
    setClonedVoice(newClonedVoice);
    setSelectedVoiceId(newClonedVoice.id); // Auto-select the new voice

    event.target.value = ''; // Reset file input
  }, []);

  const triggerImportMp3 = useCallback(() => {
    mp3InputRef.current?.click();
  }, []);

  const handleReset = useCallback(() => {
    setRows([]);
    setClonedVoice(null);
    setSelectedVoiceId(VOICES[0].id);
  }, []);
  
  const availableVoices = [...VOICES, ...(clonedVoice ? [clonedVoice] : [])];
  
  const handlePreviewVoice = useCallback(() => {
    const voice = availableVoices.find(v => v.id === selectedVoiceId);
    if (voice) {
      const textToSpeak = voice.id === 'cloned-voice'
        ? 'This is a preview of the cloned voice.'
        : `This is a preview of the ${voice.name} voice.`;
      
      ttsService.speak(textToSpeak, voice, 1)
        .catch(err => console.error("Preview failed:", err));
    }
  }, [selectedVoiceId, availableVoices]);

  const handleStartProcessing = useCallback(async () => {
    setIsProcessing(true);
    const voice = availableVoices.find(v => v.id === selectedVoiceId);
    if (!voice) {
      console.error("Selected voice not found");
      setIsProcessing(false);
      return;
    }

    for (const row of rows) {
      if (row.status === Status.PENDING) {
        setRows(currentRows =>
          currentRows.map(r => r.id === row.id ? { ...r, status: Status.PROCESSING } : r)
        );
        try {
          const { duration, audioBlob } = await ttsService.speak(row.content, voice, row.speed);
          const audioUrl = URL.createObjectURL(audioBlob);
          const timing = new Date(duration * 1000).toISOString().substr(14, 5);
          setRows(currentRows =>
            currentRows.map(r => r.id === row.id ? { ...r, status: Status.DONE, timing, audioUrl } : r)
          );
        } catch (error) {
          console.error(`Failed to process row ${row.id}:`, error);
          setRows(currentRows =>
            currentRows.map(r => r.id === row.id ? { ...r, status: Status.ERROR } : r)
          );
        }
      }
    }

    setIsProcessing(false);
  }, [rows, selectedVoiceId, availableVoices]);

  return (
    <div className="min-h-screen bg-gray-900 text-gray-200 font-sans p-4 flex flex-col">
      <h1 className="text-2xl font-bold text-center mb-1 text-cyan-400">Voice Tool Pro v1.0</h1>
      <p className="text-center text-gray-500 mb-4">- @huyit32 inspired -</p>
      
      <div className="bg-gray-800 border border-gray-700 rounded-lg shadow-lg p-4 flex-grow flex flex-col">
        <Header 
          onImport={triggerImport}
          onReset={handleReset}
          onImportMp3={triggerImportMp3}
        />
        <input type="file" ref={fileInputRef} onChange={handleImportExcel} accept=".xlsx, .xls" className="hidden" />
        <input type="file" ref={mp3InputRef} onChange={handleImportMp3} accept=".mp3" className="hidden" />

        <div className="border-b border-gray-600 my-4"></div>

        <Settings 
          voices={availableVoices}
          selectedVoiceId={selectedVoiceId}
          onVoiceChange={setSelectedVoiceId}
          onPreview={handlePreviewVoice}
          onStart={handleStartProcessing}
          isProcessing={isProcessing}
        />

        <div className="border-b border-gray-600 my-4"></div>

        <DataTable rows={rows} />
      </div>
    </div>
  );
};

export default App;# Getting Started

## How to use

Run the following commands in the root directory.

```bash
npm install
npm run build
npm run start
```
