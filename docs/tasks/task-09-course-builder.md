# Task 09: Course Builder

## Summary

Create server functions and pages for Dinas Admin to manage courses, lessons (video/text/hybrid), and quizzes.

## Prerequisites

- Task 05 (Protected Layouts & RBAC)

## Goal

Dinas Admin can create courses, add hybrid lessons (video, text, or video+text), attach quizzes to lessons, and publish courses.

## Files to Create

- `src/server/functions/courses.ts`
- `src/server/functions/lessons.ts`
- `src/server/functions/quizzes.ts`
- `src/components/course-builder/lesson-form.tsx`
- `src/components/course-builder/quiz-form.tsx`
- `src/routes/_auth/courses.tsx`
- `src/routes/_auth/courses.new.tsx`
- `src/routes/_auth/courses.$id.edit.tsx`

---

## Step 1: Create `src/server/functions/courses.ts`

```typescript
import { createServerFn } from "@tanstack/react-start";
import { db } from "@/lib/db";
import { courses, lessons } from "@/lib/db/schema";
import { eq, and, count } from "drizzle-orm";
import { z } from "zod";
import { zodValidator } from "@tanstack/zod-adapter";

export const listCourses = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ tenantId: z.number() })))
  .handler(async ({ data }) => {
    return db
      .select()
      .from(courses)
      .where(eq(courses.tenantId, data.tenantId))
      .orderBy(courses.createdAt);
  });

export const getCourse = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ id: z.number() })))
  .handler(async ({ data }) => {
    const [course] = await db
      .select()
      .from(courses)
      .where(eq(courses.id, data.id))
      .limit(1);
    return course ?? null;
  });

export const getCourseWithLessons = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ id: z.number() })))
  .handler(async ({ data }) => {
    const [course] = await db
      .select()
      .from(courses)
      .where(eq(courses.id, data.id))
      .limit(1);

    if (!course) return null;

    const courseLessons = await db
      .select()
      .from(lessons)
      .where(eq(lessons.courseId, data.id))
      .orderBy(lessons.order);

    return { ...course, lessons: courseLessons };
  });

export const createCourse = createServerFn({ method: "POST" })
  .inputValidator(
    zodValidator(
      z.object({
        tenantId: z.number(),
        title: z.string().min(1),
        description: z.string().optional(),
        thumbnailUrl: z.string().optional(),
      })
    )
  )
  .handler(async ({ data }) => {
    const [course] = await db.insert(courses).values(data).returning();
    return course;
  });

export const updateCourse = createServerFn({ method: "POST" })
  .inputValidator(
    zodValidator(
      z.object({
        id: z.number(),
        title: z.string().min(1).optional(),
        description: z.string().optional(),
        status: z.enum(["draft", "published", "archived"]).optional(),
        thumbnailUrl: z.string().optional(),
      })
    )
  )
  .handler(async ({ data }) => {
    const { id, ...updates } = data;
    const [course] = await db
      .update(courses)
      .set({ ...updates, updatedAt: new Date() })
      .where(eq(courses.id, id))
      .returning();
    return course;
  });

export const deleteCourse = createServerFn({ method: "POST" })
  .inputValidator(zodValidator(z.object({ id: z.number() })))
  .handler(async ({ data }) => {
    await db.delete(courses).where(eq(courses.id, data.id));
  });
```

---

## Step 2: Create `src/server/functions/lessons.ts`

```typescript
import { createServerFn } from "@tanstack/react-start";
import { db } from "@/lib/db";
import { lessons } from "@/lib/db/schema";
import { eq } from "drizzle-orm";
import { z } from "zod";
import { zodValidator } from "@tanstack/zod-adapter";

const createLessonSchema = z.object({
  courseId: z.number(),
  title: z.string().min(1),
  order: z.number().default(0),
  type: z.enum(["video", "text", "video_text"]),
  videoUrl: z.string().nullable().optional(),
  durationSeconds: z.number().nullable().optional(),
  textContent: z.string().nullable().optional(),
});

export const createLesson = createServerFn({ method: "POST" })
  .inputValidator(zodValidator(createLessonSchema))
  .handler(async ({ data }) => {
    const [lesson] = await db.insert(lessons).values(data).returning();
    return lesson;
  });

export const updateLesson = createServerFn({ method: "POST" })
  .inputValidator(
    zodValidator(
      z.object({
        id: z.number(),
        title: z.string().min(1).optional(),
        order: z.number().optional(),
        type: z.enum(["video", "text", "video_text"]).optional(),
        videoUrl: z.string().nullable().optional(),
        durationSeconds: z.number().nullable().optional(),
        textContent: z.string().nullable().optional(),
      })
    )
  )
  .handler(async ({ data }) => {
    const { id, ...updates } = data;
    const [lesson] = await db
      .update(lessons)
      .set({ ...updates, updatedAt: new Date() })
      .where(eq(lessons.id, id))
      .returning();
    return lesson;
  });

export const deleteLesson = createServerFn({ method: "POST" })
  .inputValidator(zodValidator(z.object({ id: z.number() })))
  .handler(async ({ data }) => {
    await db.delete(lessons).where(eq(lessons.id, data.id));
  });

export const getLesson = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ id: z.number() })))
  .handler(async ({ data }) => {
    const [lesson] = await db
      .select()
      .from(lessons)
      .where(eq(lessons.id, data.id))
      .limit(1);
    return lesson ?? null;
  });
```

---

## Step 3: Create `src/server/functions/quizzes.ts`

```typescript
import { createServerFn } from "@tanstack/react-start";
import { db } from "@/lib/db";
import { quizzes, lessonProgress, type QuizQuestion } from "@/lib/db/schema";
import { eq, and } from "drizzle-orm";
import { z } from "zod";
import { zodValidator } from "@tanstack/zod-adapter";

const quizQuestionSchema = z.object({
  question: z.string().min(1),
  options: z.array(z.string()).min(2),
  correctAnswer: z.number().min(0),
});

export const getQuizByLesson = createServerFn({ method: "GET" })
  .inputValidator(zodValidator(z.object({ lessonId: z.number() })))
  .handler(async ({ data }) => {
    const [quiz] = await db
      .select()
      .from(quizzes)
      .where(eq(quizzes.lessonId, data.lessonId))
      .limit(1);
    return quiz ?? null;
  });

export const upsertQuiz = createServerFn({ method: "POST" })
  .inputValidator(
    zodValidator(
      z.object({
        lessonId: z.number(),
        title: z.string().min(1),
        passingScore: z.number().min(0).max(100),
        questions: z.array(quizQuestionSchema),
      })
    )
  )
  .handler(async ({ data }) => {
    // Check if quiz already exists for this lesson
    const [existing] = await db
      .select()
      .from(quizzes)
      .where(eq(quizzes.lessonId, data.lessonId))
      .limit(1);

    if (existing) {
      const [updated] = await db
        .update(quizzes)
        .set({
          title: data.title,
          passingScore: data.passingScore,
          questions: data.questions,
        })
        .where(eq(quizzes.id, existing.id))
        .returning();
      return updated;
    }

    const [created] = await db.insert(quizzes).values(data).returning();
    return created;
  });

export const submitQuiz = createServerFn({ method: "POST" })
  .inputValidator(
    zodValidator(
      z.object({
        quizId: z.number(),
        enrollmentId: z.number(),
        lessonId: z.number(),
        answers: z.array(z.number()), // index per question
      })
    )
  )
  .handler(async ({ data }) => {
    const [quiz] = await db
      .select()
      .from(quizzes)
      .where(eq(quizzes.id, data.quizId))
      .limit(1);

    if (!quiz) throw new Error("Quiz tidak ditemukan");

    const questions = quiz.questions as QuizQuestion[];
    let correct = 0;
    for (let i = 0; i < questions.length; i++) {
      if (data.answers[i] === questions[i].correctAnswer) {
        correct++;
      }
    }

    const score = Math.round((correct / questions.length) * 100);
    const passed = score >= quiz.passingScore;

    // Update lesson_progress
    const [existing] = await db
      .select()
      .from(lessonProgress)
      .where(
        and(
          eq(lessonProgress.enrollmentId, data.enrollmentId),
          eq(lessonProgress.lessonId, data.lessonId)
        )
      )
      .limit(1);

    if (existing) {
      await db
        .update(lessonProgress)
        .set({ quizScore: score, quizPassed: passed })
        .where(eq(lessonProgress.id, existing.id));
    } else {
      await db.insert(lessonProgress).values({
        enrollmentId: data.enrollmentId,
        lessonId: data.lessonId,
        quizScore: score,
        quizPassed: passed,
        completed: passed,
      });
    }

    return { score, passed, total: questions.length, correct };
  });
```

---

## Step 4: Create `src/components/course-builder/lesson-form.tsx`

```tsx
import { useState } from "react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Textarea } from "@/components/ui/textarea";
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";

type LessonType = "video" | "text" | "video_text";

type LessonFormData = {
  title: string;
  type: LessonType;
  videoUrl: string;
  durationSeconds: number | null;
  textContent: string;
};

type Props = {
  initial?: Partial<LessonFormData>;
  onSubmit: (data: LessonFormData) => void;
  submitLabel?: string;
};

export function LessonForm({ initial, onSubmit, submitLabel = "Simpan" }: Props) {
  const [title, setTitle] = useState(initial?.title ?? "");
  const [type, setType] = useState<LessonType>(initial?.type ?? "video");
  const [videoUrl, setVideoUrl] = useState(initial?.videoUrl ?? "");
  const [durationSeconds, setDurationSeconds] = useState<number | null>(
    initial?.durationSeconds ?? null
  );
  const [textContent, setTextContent] = useState(initial?.textContent ?? "");

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    onSubmit({ title, type, videoUrl, durationSeconds, textContent });
  }

  const showVideo = type === "video" || type === "video_text";
  const showText = type === "text" || type === "video_text";

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div className="space-y-2">
        <Label>Judul Materi</Label>
        <Input value={title} onChange={(e) => setTitle(e.target.value)} required />
      </div>

      <div className="space-y-2">
        <Label>Tipe</Label>
        <Select value={type} onValueChange={(v) => setType(v as LessonType)}>
          <SelectTrigger>
            <SelectValue />
          </SelectTrigger>
          <SelectContent>
            <SelectItem value="video">Video</SelectItem>
            <SelectItem value="text">Teks</SelectItem>
            <SelectItem value="video_text">Video + Teks</SelectItem>
          </SelectContent>
        </Select>
      </div>

      {showVideo && (
        <>
          <div className="space-y-2">
            <Label>URL YouTube (Unlisted)</Label>
            <Input
              value={videoUrl}
              onChange={(e) => setVideoUrl(e.target.value)}
              placeholder="https://www.youtube.com/watch?v=..."
              required={type === "video"}
            />
          </div>
          <div className="space-y-2">
            <Label>Durasi (detik)</Label>
            <Input
              type="number"
              value={durationSeconds ?? ""}
              onChange={(e) =>
                setDurationSeconds(e.target.value ? Number(e.target.value) : null)
              }
            />
          </div>
        </>
      )}

      {showText && (
        <div className="space-y-2">
          <Label>Konten Teks (Markdown)</Label>
          <Textarea
            value={textContent}
            onChange={(e) => setTextContent(e.target.value)}
            rows={10}
            required={type === "text"}
          />
        </div>
      )}

      <Button type="submit">{submitLabel}</Button>
    </form>
  );
}
```

---

## Step 5: Create `src/components/course-builder/quiz-form.tsx`

```tsx
import { useState } from "react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Card, CardContent } from "@/components/ui/card";
import { Plus, Trash2 } from "lucide-react";
import type { QuizQuestion } from "@/lib/db/schema";

type Props = {
  initial?: { title: string; passingScore: number; questions: QuizQuestion[] };
  onSubmit: (data: { title: string; passingScore: number; questions: QuizQuestion[] }) => void;
};

export function QuizForm({ initial, onSubmit }: Props) {
  const [title, setTitle] = useState(initial?.title ?? "Quiz");
  const [passingScore, setPassingScore] = useState(initial?.passingScore ?? 70);
  const [questions, setQuestions] = useState<QuizQuestion[]>(
    initial?.questions ?? []
  );

  function addQuestion() {
    setQuestions((q) => [
      ...q,
      { question: "", options: ["", ""], correctAnswer: 0 },
    ]);
  }

  function removeQuestion(index: number) {
    setQuestions((q) => q.filter((_, i) => i !== index));
  }

  function updateQuestion(index: number, field: string, value: string) {
    setQuestions((q) =>
      q.map((item, i) => (i === index ? { ...item, [field]: value } : item))
    );
  }

  function updateOption(qIndex: number, oIndex: number, value: string) {
    setQuestions((q) =>
      q.map((item, i) =>
        i === qIndex
          ? { ...item, options: item.options.map((o, j) => (j === oIndex ? value : o)) }
          : item
      )
    );
  }

  function addOption(qIndex: number) {
    setQuestions((q) =>
      q.map((item, i) =>
        i === qIndex ? { ...item, options: [...item.options, ""] } : item
      )
    );
  }

  function setCorrectAnswer(qIndex: number, oIndex: number) {
    setQuestions((q) =>
      q.map((item, i) =>
        i === qIndex ? { ...item, correctAnswer: oIndex } : item
      )
    );
  }

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    onSubmit({ title, passingScore, questions });
  }

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div className="grid grid-cols-2 gap-4">
        <div className="space-y-2">
          <Label>Judul Quiz</Label>
          <Input value={title} onChange={(e) => setTitle(e.target.value)} required />
        </div>
        <div className="space-y-2">
          <Label>Skor Minimum (%)</Label>
          <Input
            type="number"
            min={0}
            max={100}
            value={passingScore}
            onChange={(e) => setPassingScore(Number(e.target.value))}
          />
        </div>
      </div>

      {questions.map((q, qi) => (
        <Card key={qi}>
          <CardContent className="space-y-3 pt-4">
            <div className="flex items-center justify-between">
              <Label>Pertanyaan {qi + 1}</Label>
              <Button type="button" variant="ghost" size="sm" onClick={() => removeQuestion(qi)}>
                <Trash2 className="h-4 w-4" />
              </Button>
            </div>
            <Input
              value={q.question}
              onChange={(e) => updateQuestion(qi, "question", e.target.value)}
              placeholder="Tulis pertanyaan..."
              required
            />
            <div className="space-y-2">
              {q.options.map((opt, oi) => (
                <div key={oi} className="flex items-center gap-2">
                  <input
                    type="radio"
                    name={`correct-${qi}`}
                    checked={q.correctAnswer === oi}
                    onChange={() => setCorrectAnswer(qi, oi)}
                  />
                  <Input
                    value={opt}
                    onChange={(e) => updateOption(qi, oi, e.target.value)}
                    placeholder={`Opsi ${oi + 1}`}
                    required
                  />
                </div>
              ))}
              <Button type="button" variant="outline" size="sm" onClick={() => addOption(qi)}>
                Tambah Opsi
              </Button>
            </div>
          </CardContent>
        </Card>
      ))}

      <Button type="button" variant="outline" onClick={addQuestion}>
        <Plus className="mr-2 h-4 w-4" />
        Tambah Pertanyaan
      </Button>

      <div>
        <Button type="submit">Simpan Quiz</Button>
      </div>
    </form>
  );
}
```

---

## Step 6: Create `src/routes/_auth/courses.tsx`

```tsx
import { createFileRoute, Link } from "@tanstack/react-router";
import { listCourses } from "@/server/functions/courses";
import { Button } from "@/components/ui/button";
import { Badge } from "@/components/ui/badge";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Plus } from "lucide-react";

export const Route = createFileRoute("/_auth/courses")({
  loader: async ({ context }) => {
    const tenantId = context.session.profile.tenantId;
    if (!tenantId) return [];
    return listCourses({ data: { tenantId } });
  },
  component: CoursesPage,
});

function CoursesPage() {
  const courses = Route.useLoaderData();
  const { session } = Route.useRouteContext();
  const isDinasAdmin = session.profile.role === "dinas_admin";

  return (
    <div className="space-y-4">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold">Kursus</h1>
        {isDinasAdmin && (
          <Button asChild>
            <Link to="/courses/new">
              <Plus className="mr-2 h-4 w-4" />
              Buat Kursus
            </Link>
          </Button>
        )}
      </div>
      <div className="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-3">
        {courses.map((c) => (
          <Card key={c.id}>
            <CardHeader>
              <div className="flex items-center justify-between">
                <CardTitle className="text-lg">{c.title}</CardTitle>
                <Badge variant={c.status === "published" ? "default" : "secondary"}>
                  {c.status}
                </Badge>
              </div>
            </CardHeader>
            <CardContent>
              <p className="mb-4 text-sm text-muted-foreground">
                {c.description ?? "Belum ada deskripsi"}
              </p>
              <div className="flex gap-2">
                {isDinasAdmin && (
                  <>
                    <Button size="sm" variant="outline" asChild>
                      <Link to="/courses/$id/edit" params={{ id: String(c.id) }}>
                        Edit
                      </Link>
                    </Button>
                    <Button size="sm" variant="outline" asChild>
                      <Link to="/courses/$id/assign" params={{ id: String(c.id) }}>
                        Assign
                      </Link>
                    </Button>
                  </>
                )}
              </div>
            </CardContent>
          </Card>
        ))}
      </div>
    </div>
  );
}
```

---

## Step 7: Create `src/routes/_auth/courses.new.tsx`

```tsx
import { createFileRoute, useNavigate } from "@tanstack/react-router";
import { useState } from "react";
import { createCourse } from "@/server/functions/courses";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Textarea } from "@/components/ui/textarea";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export const Route = createFileRoute("/_auth/courses/new")({
  component: NewCoursePage,
});

function NewCoursePage() {
  const navigate = useNavigate();
  const { session } = Route.useRouteContext();
  const [title, setTitle] = useState("");
  const [description, setDescription] = useState("");

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    const course = await createCourse({
      data: {
        tenantId: session.profile.tenantId!,
        title,
        description,
      },
    });
    navigate({ to: "/courses/$id/edit", params: { id: String(course.id) } });
  }

  return (
    <Card className="max-w-lg">
      <CardHeader>
        <CardTitle>Buat Kursus Baru</CardTitle>
      </CardHeader>
      <CardContent>
        <form onSubmit={handleSubmit} className="space-y-4">
          <div className="space-y-2">
            <Label>Judul Kursus</Label>
            <Input value={title} onChange={(e) => setTitle(e.target.value)} required />
          </div>
          <div className="space-y-2">
            <Label>Deskripsi</Label>
            <Textarea value={description} onChange={(e) => setDescription(e.target.value)} rows={4} />
          </div>
          <Button type="submit">Buat & Tambah Materi</Button>
        </form>
      </CardContent>
    </Card>
  );
}
```

---

## Step 8: Create `src/routes/_auth/courses.$id.edit.tsx`

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { useState } from "react";
import { getCourseWithLessons, updateCourse } from "@/server/functions/courses";
import { createLesson, deleteLesson } from "@/server/functions/lessons";
import { upsertQuiz, getQuizByLesson } from "@/server/functions/quizzes";
import { LessonForm } from "@/components/course-builder/lesson-form";
import { QuizForm } from "@/components/course-builder/quiz-form";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Textarea } from "@/components/ui/textarea";
import { Badge } from "@/components/ui/badge";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import {
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from "@/components/ui/dialog";
import { Plus, Trash2 } from "lucide-react";

export const Route = createFileRoute("/_auth/courses/$id/edit")({
  loader: async ({ params }) => {
    return getCourseWithLessons({ data: { id: Number(params.id) } });
  },
  component: EditCoursePage,
});

function EditCoursePage() {
  const courseData = Route.useLoaderData();
  const [title, setTitle] = useState(courseData?.title ?? "");
  const [description, setDescription] = useState(courseData?.description ?? "");
  const [lessonDialogOpen, setLessonDialogOpen] = useState(false);
  const [quizDialogLesson, setQuizDialogLesson] = useState<number | null>(null);

  if (!courseData) return <p>Kursus tidak ditemukan.</p>;

  async function handleUpdateCourse() {
    await updateCourse({ data: { id: courseData!.id, title, description } });
  }

  async function handlePublish() {
    await updateCourse({ data: { id: courseData!.id, status: "published" } });
    window.location.reload();
  }

  async function handleAddLesson(data: {
    title: string;
    type: "video" | "text" | "video_text";
    videoUrl: string;
    durationSeconds: number | null;
    textContent: string;
  }) {
    await createLesson({
      data: {
        courseId: courseData!.id,
        title: data.title,
        type: data.type,
        order: courseData!.lessons.length,
        videoUrl: data.videoUrl || null,
        durationSeconds: data.durationSeconds,
        textContent: data.textContent || null,
      },
    });
    setLessonDialogOpen(false);
    window.location.reload();
  }

  async function handleDeleteLesson(lessonId: number) {
    await deleteLesson({ data: { id: lessonId } });
    window.location.reload();
  }

  async function handleSaveQuiz(data: {
    title: string;
    passingScore: number;
    questions: { question: string; options: string[]; correctAnswer: number }[];
  }) {
    if (quizDialogLesson === null) return;
    await upsertQuiz({ data: { lessonId: quizDialogLesson, ...data } });
    setQuizDialogLesson(null);
  }

  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold">Edit Kursus</h1>
        <div className="flex gap-2">
          <Badge variant="secondary">{courseData.status}</Badge>
          {courseData.status === "draft" && (
            <Button onClick={handlePublish} size="sm">
              Publish
            </Button>
          )}
        </div>
      </div>

      {/* Course Details */}
      <Card>
        <CardHeader>
          <CardTitle>Detail Kursus</CardTitle>
        </CardHeader>
        <CardContent className="space-y-4">
          <div className="space-y-2">
            <Label>Judul</Label>
            <Input value={title} onChange={(e) => setTitle(e.target.value)} />
          </div>
          <div className="space-y-2">
            <Label>Deskripsi</Label>
            <Textarea
              value={description}
              onChange={(e) => setDescription(e.target.value)}
              rows={3}
            />
          </div>
          <Button onClick={handleUpdateCourse} variant="outline">
            Simpan Detail
          </Button>
        </CardContent>
      </Card>

      {/* Lessons */}
      <Card>
        <CardHeader className="flex flex-row items-center justify-between">
          <CardTitle>Materi ({courseData.lessons.length})</CardTitle>
          <Dialog open={lessonDialogOpen} onOpenChange={setLessonDialogOpen}>
            <DialogTrigger asChild>
              <Button size="sm">
                <Plus className="mr-2 h-4 w-4" />
                Tambah Materi
              </Button>
            </DialogTrigger>
            <DialogContent className="max-w-lg">
              <DialogHeader>
                <DialogTitle>Tambah Materi Baru</DialogTitle>
              </DialogHeader>
              <LessonForm onSubmit={handleAddLesson} />
            </DialogContent>
          </Dialog>
        </CardHeader>
        <CardContent>
          <div className="space-y-2">
            {courseData.lessons.map((lesson, i) => (
              <div
                key={lesson.id}
                className="flex items-center justify-between rounded-md border p-3"
              >
                <div>
                  <p className="font-medium">
                    {i + 1}. {lesson.title}
                  </p>
                  <Badge variant="outline" className="mt-1 text-xs">
                    {lesson.type}
                  </Badge>
                </div>
                <div className="flex gap-2">
                  <Button
                    size="sm"
                    variant="outline"
                    onClick={() => setQuizDialogLesson(lesson.id)}
                  >
                    Quiz
                  </Button>
                  <Button
                    size="sm"
                    variant="ghost"
                    onClick={() => handleDeleteLesson(lesson.id)}
                  >
                    <Trash2 className="h-4 w-4" />
                  </Button>
                </div>
              </div>
            ))}
          </div>
        </CardContent>
      </Card>

      {/* Quiz Dialog */}
      <Dialog
        open={quizDialogLesson !== null}
        onOpenChange={(open) => !open && setQuizDialogLesson(null)}
      >
        <DialogContent className="max-w-2xl max-h-[80vh] overflow-y-auto">
          <DialogHeader>
            <DialogTitle>Edit Quiz</DialogTitle>
          </DialogHeader>
          <QuizForm onSubmit={handleSaveQuiz} />
        </DialogContent>
      </Dialog>
    </div>
  );
}
```

---

## Step 9: Commit

```bash
git add src/server/functions/courses.ts src/server/functions/lessons.ts src/server/functions/quizzes.ts src/components/course-builder/ src/routes/_auth/courses*
git commit -m "feat: course builder — CRUD courses, lessons (video/text/hybrid), quizzes"
```

---

## Verification

- [ ] TypeScript compiles without errors (`npx tsc --noEmit`)
- [ ] Course creation flow works end-to-end (create → edit page redirect)
- [ ] Lessons can be added with all 3 types (video, text, video_text)
- [ ] Video URL and duration fields appear only for video/video_text types
- [ ] Text content textarea appears only for text/video_text types
- [ ] Quiz form allows adding/removing questions and options
- [ ] Correct answer radio selection works per question
- [ ] Publish button changes course status from draft to published
- [ ] Lesson delete removes lesson from list
