# Task 12: Lesson Viewer & Progress Tracking

## Summary
Create lesson viewer components (video/text/hybrid), quiz player, and the lesson page with progress tracking integration.

## Prerequisites
- Task 11 (Learner Course Catalog) — completed and committed

## Goal
Learners can view lessons (YouTube video, text, or both), take quizzes, mark lessons complete, and have their progress tracked automatically.

## Files to Create
- `src/components/lesson-viewer/video-player.tsx`
- `src/components/lesson-viewer/text-content.tsx`
- `src/components/lesson-viewer/lesson-layout.tsx`
- `src/components/quiz/quiz-player.tsx`
- `src/components/quiz/quiz-result.tsx`
- `src/routes/_auth/courses.$id.lessons.$lessonId.tsx`

## Steps

### Step 1: Install react-markdown
- [ ] Run:
```bash
npm install react-markdown
```

### Step 2: Create src/components/lesson-viewer/video-player.tsx
- [ ] Write `src/components/lesson-viewer/video-player.tsx`:
```tsx
function extractYoutubeId(url: string): string | null {
  const match = url.match(
    /(?:youtube\.com\/(?:watch\?v=|embed\/)|youtu\.be\/)([a-zA-Z0-9_-]{11})/
  );
  return match?.[1] ?? null;
}

export function VideoPlayer({ url }: { url: string }) {
  const videoId = extractYoutubeId(url);
  if (!videoId) return <p className="text-destructive">URL video tidak valid.</p>;

  return (
    <div className="aspect-video w-full overflow-hidden rounded-lg">
      <iframe
        src={`https://www.youtube.com/embed/${videoId}?rel=0`}
        className="h-full w-full"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowFullScreen
        title="Video lesson"
      />
    </div>
  );
}
```

### Step 3: Create src/components/lesson-viewer/text-content.tsx
- [ ] Write `src/components/lesson-viewer/text-content.tsx`:
```tsx
import ReactMarkdown from "react-markdown";

export function TextContent({ content }: { content: string }) {
  return (
    <div className="prose prose-neutral max-w-none">
      <ReactMarkdown>{content}</ReactMarkdown>
    </div>
  );
}
```

### Step 4: Create src/components/lesson-viewer/lesson-layout.tsx
- [ ] Write `src/components/lesson-viewer/lesson-layout.tsx`:
```tsx
import { VideoPlayer } from "./video-player";
import { TextContent } from "./text-content";

type Lesson = {
  type: "video" | "text" | "video_text";
  videoUrl: string | null;
  textContent: string | null;
};

export function LessonLayout({ lesson }: { lesson: Lesson }) {
  return (
    <div className="space-y-6">
      {(lesson.type === "video" || lesson.type === "video_text") &&
        lesson.videoUrl && <VideoPlayer url={lesson.videoUrl} />}

      {(lesson.type === "text" || lesson.type === "video_text") &&
        lesson.textContent && <TextContent content={lesson.textContent} />}
    </div>
  );
}
```

### Step 5: Create src/components/quiz/quiz-player.tsx
- [ ] Write `src/components/quiz/quiz-player.tsx`:
```tsx
import { useState } from "react";
import { Button } from "@/components/ui/button";

type Question = {
  question: string;
  options: string[];
  correctAnswer: number;
};

type Props = {
  questions: Question[];
  onSubmit: (answers: number[]) => void;
};

export function QuizPlayer({ questions, onSubmit }: Props) {
  const [answers, setAnswers] = useState<number[]>(
    new Array(questions.length).fill(-1)
  );

  function selectAnswer(qIndex: number, oIndex: number) {
    setAnswers((prev) => prev.map((a, i) => (i === qIndex ? oIndex : a)));
  }

  function handleSubmit() {
    if (answers.some((a) => a === -1)) return;
    onSubmit(answers);
  }

  const allAnswered = answers.every((a) => a !== -1);

  return (
    <div className="space-y-4">
      {questions.map((q, qi) => (
        <div key={qi} className="space-y-2">
          <p className="font-medium">
            {qi + 1}. {q.question}
          </p>
          <div className="space-y-1">
            {q.options.map((opt, oi) => (
              <label
                key={oi}
                className="flex cursor-pointer items-center gap-3 rounded-md border p-2 hover:bg-accent"
              >
                <input
                  type="radio"
                  name={`q-${qi}`}
                  checked={answers[qi] === oi}
                  onChange={() => selectAnswer(qi, oi)}
                />
                <span>{opt}</span>
              </label>
            ))}
          </div>
        </div>
      ))}
      <Button onClick={handleSubmit} disabled={!allAnswered}>
        Kirim Jawaban
      </Button>
    </div>
  );
}
```

### Step 6: Create src/components/quiz/quiz-result.tsx
- [ ] Write `src/components/quiz/quiz-result.tsx`:
```tsx
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { CheckCircle2, XCircle } from "lucide-react";

type Props = {
  result: { score: number; passed: boolean; total: number; correct: number };
};

export function QuizResult({ result }: Props) {
  return (
    <Card>
      <CardHeader>
        <CardTitle className="flex items-center gap-2">
          {result.passed ? (
            <CheckCircle2 className="h-5 w-5 text-green-600" />
          ) : (
            <XCircle className="h-5 w-5 text-destructive" />
          )}
          Hasil Quiz
        </CardTitle>
      </CardHeader>
      <CardContent className="space-y-2">
        <p className="text-3xl font-bold">{result.score}%</p>
        <p className="text-sm text-muted-foreground">
          {result.correct} dari {result.total} benar
        </p>
        {result.passed ? (
          <p className="text-sm text-green-600">Selamat, Anda lulus!</p>
        ) : (
          <p className="text-sm text-destructive">
            Maaf, Anda belum lulus. Silakan coba lagi.
          </p>
        )}
      </CardContent>
    </Card>
  );
}
```

### Step 7: Create src/routes/_auth/courses.$id.lessons.$lessonId.tsx
- [ ] Write `src/routes/_auth/courses.$id.lessons.$lessonId.tsx`:
```tsx
import { createFileRoute, Link } from "@tanstack/react-router";
import { useState } from "react";
import { getLesson } from "@/server/functions/lessons";
import { getQuizByLesson, submitQuiz } from "@/server/functions/quizzes";
import {
  getEnrollment,
  updateLessonProgress,
  recalcEnrollmentProgress,
} from "@/server/functions/enrollments";
import { LessonLayout } from "@/components/lesson-viewer/lesson-layout";
import { QuizPlayer } from "@/components/quiz/quiz-player";
import { QuizResult } from "@/components/quiz/quiz-result";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { CheckCircle2 } from "lucide-react";

export const Route = createFileRoute(
  "/_auth/courses/$id/lessons/$lessonId"
)({
  loader: async ({ params, context }) => {
    const courseId = Number(params.id);
    const lessonId = Number(params.lessonId);

    const [lesson, quiz, enrollment] = await Promise.all([
      getLesson({ data: { id: lessonId } }),
      getQuizByLesson({ data: { lessonId } }),
      getEnrollment({
        data: { userId: context.session.user.id, courseId },
      }),
    ]);

    return { lesson, quiz, enrollment, courseId };
  },
  component: LessonPage,
});

function LessonPage() {
  const { lesson, quiz, enrollment, courseId } = Route.useLoaderData();
  const [quizResult, setQuizResult] = useState<{
    score: number;
    passed: boolean;
    total: number;
    correct: number;
  } | null>(null);
  const [markedComplete, setMarkedComplete] = useState(false);

  if (!lesson) return <p>Materi tidak ditemukan.</p>;

  async function handleMarkComplete() {
    if (!enrollment) return;
    await updateLessonProgress({
      data: {
        enrollmentId: enrollment.id,
        lessonId: lesson!.id,
        completed: true,
      },
    });
    await recalcEnrollmentProgress({
      data: { enrollmentId: enrollment.id, courseId },
    });
    setMarkedComplete(true);
  }

  async function handleQuizSubmit(answers: number[]) {
    if (!quiz || !enrollment) return;
    const result = await submitQuiz({
      data: {
        quizId: quiz.id,
        enrollmentId: enrollment.id,
        lessonId: lesson!.id,
        answers,
      },
    });
    setQuizResult(result);

    if (result.passed) {
      await recalcEnrollmentProgress({
        data: { enrollmentId: enrollment.id, courseId },
      });
    }
  }

  return (
    <div className="mx-auto max-w-4xl space-y-6">
      <div>
        <Link
          to="/courses/$id"
          params={{ id: String(courseId) }}
          className="text-sm text-muted-foreground hover:underline"
        >
          &larr; Kembali ke Daftar Materi
        </Link>
        <h1 className="mt-2 text-2xl font-bold">{lesson.title}</h1>
      </div>

      {/* Lesson content */}
      <LessonLayout lesson={lesson} />

      {/* Mark complete (for lessons without quiz) */}
      {!quiz && !markedComplete && (
        <Button onClick={handleMarkComplete}>
          <CheckCircle2 className="mr-2 h-4 w-4" />
          Tandai Selesai
        </Button>
      )}
      {markedComplete && (
        <p className="text-sm text-green-600">Materi ditandai selesai.</p>
      )}

      {/* Quiz section */}
      {quiz && !quizResult && (
        <Card>
          <CardHeader>
            <CardTitle>{quiz.title}</CardTitle>
          </CardHeader>
          <CardContent>
            <QuizPlayer
              questions={
                quiz.questions as {
                  question: string;
                  options: string[];
                  correctAnswer: number;
                }[]
              }
              onSubmit={handleQuizSubmit}
            />
          </CardContent>
        </Card>
      )}

      {quizResult && <QuizResult result={quizResult} />}
    </div>
  );
}
```

### Step 8: Commit
- [ ] Run:
```bash
git add src/components/lesson-viewer/ src/components/quiz/ src/routes/_auth/courses*lessons*
git commit -m "feat: lesson viewer — video/text/hybrid renderer, quiz player, progress tracking"
```

## Verification
- [ ] TypeScript compiles without errors
- [ ] Video lesson renders YouTube embed in responsive iframe
- [ ] Text lesson renders markdown content with prose styling
- [ ] Video+text lesson shows both video and text
- [ ] Quiz player shows radio-button options, validates all answered before submit
- [ ] Quiz result shows score, pass/fail status
- [ ] "Tandai Selesai" button appears for lessons without quiz
- [ ] Progress recalculation updates enrollment percent after completion

## Commit
```
feat: lesson viewer — video/text/hybrid renderer, quiz player, progress tracking
```
