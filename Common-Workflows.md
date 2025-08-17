# Common Workflows

This guide covers common workflows and patterns when using the Canvas LMS Kit SDK.

## Table of Contents
- [Complete Course Setup](#complete-course-setup)
- [Assignment with Rubric](#assignment-with-rubric)  
- [Module with Items](#module-with-items)
- [Content Migration](#content-migration)
- [User Enrollment Workflow](#user-enrollment-workflow)
- [Quiz Creation and Publishing](#quiz-creation-and-publishing)
- [Discussion Board Setup](#discussion-board-setup)
- [File Upload Workflow](#file-upload-workflow)

## Complete Course Setup

Setting up a complete course with all components:

```php
use CanvasLMS\Config;
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Modules\Module;
use CanvasLMS\Api\Modules\ModuleItem;
use CanvasLMS\Api\Assignments\Assignment;
use CanvasLMS\Api\Pages\Page;
use CanvasLMS\Api\Quizzes\Quiz;
use CanvasLMS\Api\DiscussionTopics\DiscussionTopic;

// 1. Create the course
$course = Course::create([
    'name' => 'Introduction to Web Development',
    'course_code' => 'WEB-101',
    'start_at' => '2025-02-01T00:00:00Z',
    'end_at' => '2025-05-15T23:59:59Z',
    'workflow_state' => 'unpublished', // Start as draft
    'syllabus_body' => '<h1>Course Overview</h1><p>Learn web development fundamentals.</p>'
]);

// 2. Set course context for course-scoped resources
Page::setCourse($course);
Quiz::setCourse($course);
Module::setCourse($course);
DiscussionTopic::setCourse($course);

// 3. Create course content pages
$syllabus = Page::create([
    'title' => 'Course Syllabus',
    'body' => '<h1>Syllabus</h1><p>Course requirements and schedule.</p>',
    'published' => true,
    'front_page' => true
]);

$resources = Page::create([
    'title' => 'Learning Resources',
    'body' => '<h1>Resources</h1><ul><li>Textbook</li><li>Online tutorials</li></ul>',
    'published' => true
]);

// 4. Create modules for course organization
$module1 = Module::create([
    'name' => 'Week 1: HTML Basics',
    'position' => 1,
    'published' => true
]);

$module2 = Module::create([
    'name' => 'Week 2: CSS Fundamentals',
    'position' => 2,
    'published' => false // Will publish later
]);

// 5. Create assignments
$assignment1 = Assignment::create([
    'course_id' => $course->id,
    'name' => 'HTML Practice Exercise',
    'description' => '<p>Create a simple HTML page with semantic elements.</p>',
    'points_possible' => 100,
    'due_at' => '2025-02-08T23:59:59Z',
    'submission_types' => ['online_upload', 'online_text_entry'],
    'published' => true
]);

// 6. Add items to modules
ModuleItem::setCourse($course);
ModuleItem::setModule($module1);

// Add page to module
$pageItem = ModuleItem::create([
    'title' => 'Read: HTML Introduction',
    'type' => 'Page',
    'page_url' => $resources->url,
    'position' => 1,
    'completion_requirement' => [
        'type' => 'must_view'
    ]
]);

// Add assignment to module
$assignmentItem = ModuleItem::create([
    'title' => 'Complete: HTML Exercise',
    'type' => 'Assignment',
    'content_id' => $assignment1->id,
    'position' => 2,
    'completion_requirement' => [
        'type' => 'must_submit'
    ]
]);

// 7. Create a quiz
$quiz = Quiz::create([
    'title' => 'HTML Basics Quiz',
    'quiz_type' => 'graded_survey',
    'time_limit' => 30,
    'points_possible' => 50,
    'show_correct_answers' => true,
    'published' => false
]);

// 8. Create a discussion
$discussion = DiscussionTopic::create([
    'title' => 'Introduce Yourself',
    'message' => '<p>Please introduce yourself to the class!</p>',
    'discussion_type' => 'threaded',
    'published' => true,
    'require_initial_post' => true
]);

// 9. Publish the course when ready
$course->workflow_state = 'available';
$course->save(); // Returns the Course instance for method chaining

// Example of fluent interface with save()
$enrollments = $course->save()->enrollments(); // Save and get enrollments
```

## Assignment with Rubric

Creating an assignment with an attached rubric for grading:

```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Assignments\Assignment;
use CanvasLMS\Api\Rubrics\Rubric;
use CanvasLMS\Api\RubricAssociations\RubricAssociation;

$course = Course::find(123);

// 1. Create the rubric
$rubric = Rubric::create([
    'context_type' => 'Course',
    'context_id' => $course->id,
    'title' => 'Essay Grading Rubric',
    'criteria' => [
        [
            'description' => 'Thesis Statement',
            'points' => 25,
            'criterion_use_range' => true,
            'ratings' => [
                ['description' => 'Excellent', 'points' => 25],
                ['description' => 'Good', 'points' => 20],
                ['description' => 'Satisfactory', 'points' => 15],
                ['description' => 'Needs Improvement', 'points' => 10]
            ]
        ],
        [
            'description' => 'Evidence and Support',
            'points' => 25,
            'criterion_use_range' => true,
            'ratings' => [
                ['description' => 'Excellent', 'points' => 25],
                ['description' => 'Good', 'points' => 20],
                ['description' => 'Satisfactory', 'points' => 15],
                ['description' => 'Needs Improvement', 'points' => 10]
            ]
        ],
        [
            'description' => 'Organization',
            'points' => 25,
            'criterion_use_range' => true,
            'ratings' => [
                ['description' => 'Excellent', 'points' => 25],
                ['description' => 'Good', 'points' => 20],
                ['description' => 'Satisfactory', 'points' => 15],
                ['description' => 'Needs Improvement', 'points' => 10]
            ]
        ],
        [
            'description' => 'Grammar and Mechanics',
            'points' => 25,
            'criterion_use_range' => true,
            'ratings' => [
                ['description' => 'Excellent', 'points' => 25],
                ['description' => 'Good', 'points' => 20],
                ['description' => 'Satisfactory', 'points' => 15],
                ['description' => 'Needs Improvement', 'points' => 10]
            ]
        ]
    ]
]);

// 2. Create the assignment
$assignment = Assignment::create([
    'course_id' => $course->id,
    'name' => 'Research Essay',
    'description' => '<p>Write a 1500-word research essay on your chosen topic.</p>',
    'points_possible' => 100,
    'due_at' => '2025-03-15T23:59:59Z',
    'submission_types' => ['online_upload'],
    'allowed_extensions' => ['doc', 'docx', 'pdf'],
    'published' => true
]);

// 3. Associate the rubric with the assignment
$association = RubricAssociation::create([
    'rubric_id' => $rubric->id,
    'association_type' => 'Assignment',
    'association_id' => $assignment->id,
    'use_for_grading' => true,
    'purpose' => 'grading'
]);
```

## Module with Items

Creating a complete module with various types of content:

```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Modules\Module;
use CanvasLMS\Api\Modules\ModuleItem;
use CanvasLMS\Api\Pages\Page;
use CanvasLMS\Api\Assignments\Assignment;
use CanvasLMS\Api\Quizzes\Quiz;
use CanvasLMS\Api\Files\File;

$course = Course::find(123);

// Set contexts
Module::setCourse($course);
Page::setCourse($course);
Quiz::setCourse($course);

// 1. Create the module
$module = Module::create([
    'name' => 'Unit 3: Advanced Concepts',
    'position' => 3,
    'prerequisite_module_ids' => [1, 2], // Must complete modules 1 and 2 first
    'completion_requirements' => [],
    'published' => false // Will publish when ready
]);

// 2. Create content for the module
$readingPage = Page::create([
    'title' => 'Unit 3 Reading Material',
    'body' => '<h1>Advanced Concepts</h1><p>Content here...</p>',
    'published' => true
]);

$videoPage = Page::create([
    'title' => 'Video Lecture',
    'body' => '<iframe src="https://youtube.com/embed/xyz"></iframe>',
    'published' => true
]);

$assignment = Assignment::create([
    'course_id' => $course->id,
    'name' => 'Unit 3 Project',
    'description' => 'Apply concepts learned in this unit.',
    'points_possible' => 150,
    'due_at' => '2025-03-20T23:59:59Z',
    'submission_types' => ['online_upload'],
    'published' => true
]);

$quiz = Quiz::create([
    'title' => 'Unit 3 Assessment',
    'quiz_type' => 'assignment',
    'time_limit' => 60,
    'points_possible' => 100,
    'shuffle_answers' => true,
    'one_question_at_a_time' => true,
    'cant_go_back' => true,
    'published' => true
]);

// 3. Add items to the module
ModuleItem::setCourse($course);
ModuleItem::setModule($module);

// Add sub-header for organization
$headerItem = ModuleItem::create([
    'title' => 'Learning Materials',
    'type' => 'SubHeader',
    'position' => 1
]);

// Add reading page
$readingItem = ModuleItem::create([
    'title' => 'Required Reading',
    'type' => 'Page',
    'page_url' => $readingPage->url,
    'position' => 2,
    'indent' => 1,
    'completion_requirement' => [
        'type' => 'must_view'
    ]
]);

// Add video page
$videoItem = ModuleItem::create([
    'title' => 'Video Lecture',
    'type' => 'Page',
    'page_url' => $videoPage->url,
    'position' => 3,
    'indent' => 1,
    'completion_requirement' => [
        'type' => 'must_view'
    ]
]);

// Add another sub-header
$assessmentHeader = ModuleItem::create([
    'title' => 'Assessments',
    'type' => 'SubHeader',
    'position' => 4
]);

// Add assignment
$assignmentItem = ModuleItem::create([
    'title' => 'Unit Project',
    'type' => 'Assignment',
    'content_id' => $assignment->id,
    'position' => 5,
    'indent' => 1,
    'completion_requirement' => [
        'type' => 'min_score',
        'min_score' => 70
    ]
]);

// Add quiz
$quizItem = ModuleItem::create([
    'title' => 'Unit Assessment',
    'type' => 'Quiz',
    'content_id' => $quiz->id,
    'position' => 6,
    'indent' => 1,
    'completion_requirement' => [
        'type' => 'must_submit'
    ]
]);

// Add external link
$externalItem = ModuleItem::create([
    'title' => 'Additional Resources',
    'type' => 'ExternalUrl',
    'external_url' => 'https://example.com/resources',
    'new_tab' => true,
    'position' => 7,
    'indent' => 1
]);

// 4. Update module with completion requirements
$module->completion_requirements = [
    ['id' => $readingItem->id, 'type' => 'must_view'],
    ['id' => $videoItem->id, 'type' => 'must_view'],
    ['id' => $assignmentItem->id, 'type' => 'min_score', 'min_score' => 70],
    ['id' => $quizItem->id, 'type' => 'must_submit']
];
$module->save(); // Returns the Module instance

// 5. Publish the module when ready
$module->published = true;
$module->save(); // Can chain methods: $module->save()->moduleItems();
```

## Content Migration

Copying content between courses:

```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\ContentMigrations\ContentMigration;

$sourceCourse = Course::find(123);
$destinationCourse = Course::find(456);

// Option 1: Copy everything
$migration = $destinationCourse->copyContentFrom($sourceCourse->id);

// Option 2: Copy everything except certain types
$migration = $destinationCourse->copyContentFrom($sourceCourse->id, [
    'except' => ['announcements', 'calendar_events', 'discussion_topics']
]);

// Option 3: Selective copy with specific items
$migration = $destinationCourse->selectiveCopyFrom($sourceCourse->id, [
    'assignments' => [1, 2, 3],        // Copy specific assignment IDs
    'quizzes' => ['quiz-1', 'quiz-2'], // Copy specific quiz IDs
    'modules' => [10, 11, 12],         // Copy specific module IDs
    'pages' => ['page-1', 'page-2']    // Copy specific page URLs
]);

// Option 4: Copy with date shifting
$migration = $destinationCourse->copyWithDateShift(
    $sourceCourse->id,
    '2024-01-01',  // Old start date
    '2025-01-01',  // New start date
    [
        'shift_dates' => true,
        'old_start_date' => '2024-01-01',
        'old_end_date' => '2024-05-15',
        'new_start_date' => '2025-01-01',
        'new_end_date' => '2025-05-15'
    ]
);

// Monitor migration progress
while (!$migration->isCompleted()) {
    $progress = $migration->getProgress();
    echo "Migration status: {$progress->workflow_state}\n";
    echo "Completion: {$progress->completion}%\n";
    
    if ($progress->workflow_state === 'failed') {
        echo "Migration failed: {$progress->message}\n";
        break;
    }
    
    sleep(5);
    $migration->refresh();
}

// Handle any migration issues
$issues = $migration->migrationIssues();
foreach ($issues as $issue) {
    echo "Issue: {$issue->description}\n";
    
    if ($issue->workflow_state === 'active') {
        // Resolve the issue
        $issue->resolve();
    }
}
```

## User Enrollment Workflow

Managing user enrollments in a course:

```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Users\User;
use CanvasLMS\Api\Enrollments\Enrollment;
use CanvasLMS\Api\Sections\Section;

$course = Course::find(123);

// 1. Create course sections
$morningSection = Section::create([
    'course_id' => $course->id,
    'name' => 'Morning Section (9:00 AM)',
    'start_at' => '2025-02-01T09:00:00Z',
    'end_at' => '2025-05-15T10:30:00Z'
]);

$afternoonSection = Section::create([
    'course_id' => $course->id,
    'name' => 'Afternoon Section (2:00 PM)',
    'start_at' => '2025-02-01T14:00:00Z',
    'end_at' => '2025-05-15T15:30:00Z'
]);

// 2. Enroll students in sections
$studentIds = [456, 457, 458, 459, 460];

foreach ($studentIds as $index => $studentId) {
    // Alternate between sections
    $section = ($index % 2 === 0) ? $morningSection : $afternoonSection;
    
    $enrollment = Enrollment::create([
        'course_id' => $course->id,
        'user_id' => $studentId,
        'type' => 'StudentEnrollment',
        'enrollment_state' => 'active',
        'course_section_id' => $section->id,
        'notify' => true // Send enrollment notification
    ]);
}

// 3. Enroll teaching assistants
$taEnrollment = Enrollment::create([
    'course_id' => $course->id,
    'user_id' => 789,
    'type' => 'TaEnrollment',
    'enrollment_state' => 'active',
    'limit_privileges_to_course_section' => false // Can access all sections
]);

// 4. Enroll instructor
$instructorEnrollment = Enrollment::create([
    'course_id' => $course->id,
    'user_id' => 999,
    'type' => 'TeacherEnrollment',
    'enrollment_state' => 'active'
]);

// 5. Get enrollments for the course
$enrollments = $course->enrollments(['state' => ['active']]); // Uses relationship method

foreach ($enrollments as $enrollment) {
    echo "User {$enrollment->user_id}: {$enrollment->type} - {$enrollment->enrollment_state}\n";
}

// 6. Manage enrollment states
// Deactivate a student (temporary removal)
$enrollment = Enrollment::find($course->id, $enrollmentId);
$enrollment->enrollment_state = 'inactive';
$enrollment->save(); // Returns Enrollment instance

// Reactivate the student
$enrollment->enrollment_state = 'active';
$enrollment->save(); // Fluent interface: $enrollment->save()->getUser();

// Conclude enrollment (end of course)
$enrollment->enrollment_state = 'completed';
$enrollment->save(); // Method chaining enabled
```

## Quiz Creation and Publishing

Creating a complete quiz with questions:

```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Quizzes\Quiz;
use CanvasLMS\Api\QuizQuestions\QuizQuestion;

$course = Course::find(123);
Quiz::setCourse($course);

// 1. Create the quiz
$quiz = Quiz::create([
    'title' => 'Midterm Exam',
    'description' => '<p>This exam covers chapters 1-5.</p>',
    'quiz_type' => 'assignment',
    'time_limit' => 90,
    'points_possible' => 100,
    'shuffle_answers' => true,
    'show_correct_answers' => false,
    'show_correct_answers_at' => '2025-03-20T00:00:00Z',
    'hide_correct_answers_at' => '2025-03-27T23:59:59Z',
    'allowed_attempts' => 2,
    'scoring_policy' => 'keep_highest',
    'one_question_at_a_time' => false,
    'cant_go_back' => false,
    'access_code' => 'MIDTERM2025',
    'ip_filter' => '192.168.1.0/24',
    'due_at' => '2025-03-15T23:59:59Z',
    'lock_at' => '2025-03-16T00:00:00Z',
    'published' => false // Will publish after adding questions
]);

// 2. Add questions to the quiz
QuizQuestion::setQuiz($quiz);

// Multiple choice question
$mcQuestion = QuizQuestion::create([
    'question_name' => 'Question 1',
    'question_text' => 'What is the capital of France?',
    'question_type' => 'multiple_choice_question',
    'points_possible' => 10,
    'answers' => [
        ['text' => 'London', 'weight' => 0],
        ['text' => 'Berlin', 'weight' => 0],
        ['text' => 'Paris', 'weight' => 100], // Correct answer
        ['text' => 'Madrid', 'weight' => 0]
    ]
]);

// True/False question
$tfQuestion = QuizQuestion::create([
    'question_name' => 'Question 2',
    'question_text' => 'The Earth is flat.',
    'question_type' => 'true_false_question',
    'points_possible' => 5,
    'answers' => [
        ['text' => 'True', 'weight' => 0],
        ['text' => 'False', 'weight' => 100] // Correct answer
    ]
]);

// Essay question
$essayQuestion = QuizQuestion::create([
    'question_name' => 'Question 3',
    'question_text' => 'Explain the importance of version control in software development.',
    'question_type' => 'essay_question',
    'points_possible' => 25
]);

// Multiple answers question
$maQuestion = QuizQuestion::create([
    'question_name' => 'Question 4',
    'question_text' => 'Which of the following are programming languages? (Select all that apply)',
    'question_type' => 'multiple_answers_question',
    'points_possible' => 15,
    'answers' => [
        ['text' => 'Python', 'weight' => 100],
        ['text' => 'HTML', 'weight' => 0],
        ['text' => 'JavaScript', 'weight' => 100],
        ['text' => 'CSS', 'weight' => 0],
        ['text' => 'Java', 'weight' => 100]
    ]
]);

// 3. Create question groups for randomization
$questionGroup = $quiz->createQuestionGroup([
    'name' => 'Chapter 3 Questions',
    'pick_count' => 2, // Pick 2 random questions from this group
    'question_points' => 10
]);

// 4. Publish the quiz
$quiz->published = true;
$quiz->save(); // Returns Quiz instance for method chaining

// 5. Get quiz statistics after students take it
$statistics = $quiz->getStatistics();
echo "Average score: {$statistics->avg_score}\n";
echo "High score: {$statistics->high_score}\n";
echo "Low score: {$statistics->low_score}\n";
```

## Discussion Board Setup

Creating a discussion board with topics and requirements:

```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\DiscussionTopics\DiscussionTopic;
use CanvasLMS\Api\Assignments\Assignment;

$course = Course::find(123);
DiscussionTopic::setCourse($course);

// 1. Create a graded discussion
$gradedDiscussion = DiscussionTopic::create([
    'title' => 'Week 3: Ethical Considerations',
    'message' => '<p>Discuss the ethical implications of AI in healthcare. Your initial post should be at least 300 words and include references.</p>',
    'discussion_type' => 'threaded',
    'published' => true,
    'delayed_post_at' => '2025-03-01T00:00:00Z', // Visible from this date
    'lock_at' => '2025-03-08T23:59:59Z', // No more posts after this
    'require_initial_post' => true, // Must post before seeing others
    'allow_rating' => true,
    'only_graders_can_rate' => false,
    'sort_by_rating' => true,
    
    // Grading settings
    'assignment' => [
        'name' => 'Week 3 Discussion',
        'points_possible' => 25,
        'grading_type' => 'points',
        'due_at' => '2025-03-05T23:59:59Z',
        'submission_types' => ['discussion_topic']
    ]
]);

// 2. Create a Q&A forum
$qaForum = DiscussionTopic::create([
    'title' => 'General Questions',
    'message' => '<p>Post your questions about the course material here.</p>',
    'discussion_type' => 'side_comment', // Q&A style
    'published' => true,
    'pinned' => true, // Keep at top of discussions list
    'allow_rating' => true,
    'only_graders_can_rate' => true // Only instructors can rate
]);

// 3. Create group discussion
$groupDiscussion = DiscussionTopic::create([
    'title' => 'Group Project Planning',
    'message' => '<p>Use this space to coordinate with your group members.</p>',
    'discussion_type' => 'threaded',
    'group_category_id' => $groupCategoryId, // Assign to group category
    'published' => true
]);

// 4. Create announcement (special type of discussion)
$announcement = DiscussionTopic::create([
    'title' => 'Important: Midterm Exam Information',
    'message' => '<p><strong>The midterm exam will be held on March 15th.</strong></p>',
    'is_announcement' => true,
    'published' => true,
    'delayed_post_at' => '2025-03-01T08:00:00Z'
]);
```

## File Upload Workflow

Uploading and organizing files:

```php
use CanvasLMS\Api\Courses\Course;
use CanvasLMS\Api\Files\File;
use CanvasLMS\Api\Folders\Folder;

$course = Course::find(123);

// 1. Create folder structure
$rootFolder = $course->getRootFolder();

$lectureFolder = Folder::create([
    'name' => 'Lecture Materials',
    'parent_folder_id' => $rootFolder->id,
    'context_type' => 'Course',
    'context_id' => $course->id
]);

$assignmentFolder = Folder::create([
    'name' => 'Assignment Resources',
    'parent_folder_id' => $rootFolder->id,
    'context_type' => 'Course',
    'context_id' => $course->id
]);

// 2. Upload files to specific folders
$syllabus = File::upload([
    'course_id' => $course->id,
    'file_path' => '/local/path/to/syllabus.pdf',
    'name' => 'Course Syllabus 2025.pdf',
    'parent_folder_id' => $rootFolder->id,
    'on_duplicate' => 'rename' // rename, overwrite, or error
]);

$lecture1 = File::upload([
    'course_id' => $course->id,
    'file_path' => '/local/path/to/lecture1.pptx',
    'name' => 'Week 1 - Introduction.pptx',
    'parent_folder_id' => $lectureFolder->id
]);

// 3. Upload multiple files
$files = [
    '/path/to/lecture2.pptx',
    '/path/to/lecture3.pptx',
    '/path/to/lecture4.pptx'
];

foreach ($files as $index => $filePath) {
    $weekNum = $index + 2;
    File::upload([
        'course_id' => $course->id,
        'file_path' => $filePath,
        'name' => "Week {$weekNum} Lecture.pptx",
        'parent_folder_id' => $lectureFolder->id
    ]);
}

// 4. Set file visibility/availability
$file = File::find($syllabus->id);
$file->hidden = false;
$file->locked = false;
$file->unlock_at = '2025-02-01T00:00:00Z';
$file->lock_at = '2025-05-15T23:59:59Z';
$file->save(); // Returns File instance, enables method chaining

// 5. Get all files in a folder
$lectureFiles = $lectureFolder->getFiles();
foreach ($lectureFiles as $file) {
    echo "File: {$file->display_name} ({$file->size} bytes)\n";
    echo "URL: {$file->url}\n";
}
```

## Best Practices

### Error Handling

Always wrap API calls in try-catch blocks:

```php
try {
    $course = Course::create($data);
} catch (CanvasApiException $e) {
    // Handle Canvas API errors
    echo "API Error: " . $e->getMessage();
    echo "Error Code: " . $e->getCode();
    
    if ($e->getCode() === 422) {
        // Validation error - check the response for details
        $errors = $e->getResponse();
        foreach ($errors as $field => $messages) {
            echo "Field {$field}: " . implode(', ', $messages) . "\n";
        }
    }
} catch (\Exception $e) {
    // Handle other errors
    echo "General Error: " . $e->getMessage();
}
```

### Batch Operations

When working with multiple items, use the simplified pagination API:

```php
// Get all courses efficiently (automatically handles pagination)
$allCourses = Course::all();
foreach ($allCourses as $course) {
    // Process each course
    processC