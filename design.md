# Design Document: VidyaAI

## Overview

VidyaAI is a web-based AI study companion designed specifically for Indian students. The system processes uploaded educational documents (PDFs, images, text files) and generates culturally appropriate study materials in Hinglish format. The architecture follows a modular design with clear separation between document processing, AI content generation, and user interface components.

The system leverages modern document processing libraries for text extraction, integrates with large language model APIs for content generation, and provides a responsive web interface optimized for Indian students' learning preferences.

## Architecture

The system follows a three-tier architecture:

### Presentation Layer
- **Web Frontend**: React-based single-page application with responsive design
- **File Upload Interface**: Drag-and-drop file upload with progress indicators
- **Content Display**: Organized sections for summaries, notes, MCQs, and short questions
- **Language Selection**: Toggle between English, Hindi, and Hinglish output formats

### Application Layer
- **Document Processing Service**: Handles file uploads and text extraction
- **AI Content Generation Service**: Manages LLM API interactions and content creation
- **Language Processing Service**: Handles multi-language support and Hinglish generation
- **Content Validation Service**: Ensures quality and accuracy of generated materials

### Data Layer
- **File Storage**: Temporary storage for uploaded documents
- **Content Cache**: Redis-based caching for generated study materials
- **User Session Management**: Stateless session handling for concurrent users

```mermaid
graph TB
    subgraph "Presentation Layer"
        UI[Web Frontend]
        Upload[File Upload Interface]
        Display[Content Display]
    end
    
    subgraph "Application Layer"
        DocProc[Document Processing Service]
        AIGen[AI Content Generation Service]
        LangProc[Language Processing Service]
        Validate[Content Validation Service]
    end
    
    subgraph "Data Layer"
        FileStore[File Storage]
        Cache[Content Cache]
        Session[Session Management]
    end
    
    subgraph "External Services"
        LLM[LLM API (OpenAI/Anthropic)]
        OCR[OCR Engine (Tesseract)]
    end
    
    UI --> Upload
    UI --> Display
    Upload --> DocProc
    DocProc --> AIGen
    AIGen --> LangProc
    LangProc --> Validate
    Validate --> Display
    
    DocProc --> FileStore
    AIGen --> Cache
    AIGen --> LLM
    DocProc --> OCR
```

## Components and Interfaces

### Document Processing Service

**Responsibilities:**
- File upload handling and validation
- Text extraction from various document formats
- Content preprocessing and cleaning

**Key Methods:**
```python
class DocumentProcessor:
    def process_pdf(self, file_path: str) -> str
    def process_image(self, file_path: str) -> str  
    def process_text(self, file_path: str) -> str
    def validate_file(self, file: UploadedFile) -> bool
    def extract_text(self, file_path: str, file_type: str) -> str
```

**Technology Stack:**
- **PDF Processing**: PyPDF2 for text-based PDFs, pdf2image + pytesseract for scanned PDFs
- **Image OCR**: Tesseract OCR engine with pytesseract Python wrapper
- **File Validation**: Custom validators for file size, type, and content

### AI Content Generation Service

**Responsibilities:**
- Generate summaries from extracted text
- Create exam-oriented study notes
- Generate MCQs and short answer questions
- Coordinate with language processing for output formatting

**Key Methods:**
```python
class AIContentGenerator:
    def generate_summary(self, text: str, language: str) -> str
    def create_study_notes(self, text: str, language: str) -> StudyNotes
    def generate_mcqs(self, text: str, count: int, language: str) -> List[MCQ]
    def generate_short_questions(self, text: str, count: int, language: str) -> List[ShortQuestion]
    def validate_content_quality(self, generated_content: str, source_text: str) -> bool
```

**LLM Integration:**
- **Primary**: OpenAI GPT-4 API for high-quality content generation
- **Fallback**: Anthropic Claude API for redundancy and cost optimization
- **Prompt Engineering**: Specialized prompts for Indian educational context and Hinglish generation

### Language Processing Service

**Responsibilities:**
- Handle multi-language content generation
- Generate natural Hinglish text mixing Hindi and English
- Maintain consistency in language patterns
- Support pure Hindi and English modes

**Key Methods:**
```python
class LanguageProcessor:
    def generate_hinglish(self, english_text: str) -> str
    def translate_to_hindi(self, english_text: str) -> str
    def validate_language_consistency(self, text: str, target_language: str) -> bool
    def detect_technical_terms(self, text: str) -> List[str]
```

**Hinglish Generation Strategy:**
- Keep technical terms in English (e.g., "photosynthesis", "algorithm")
- Use Hindi for common concepts and connectors (e.g., "aur", "lekin", "kyunki")
- Maintain 60-70% English, 30-40% Hindi ratio for optimal comprehension
- Use Devanagari script for Hindi portions with proper Unicode encoding

### Content Validation Service

**Responsibilities:**
- Verify factual accuracy of generated content
- Ensure MCQ answers are correct
- Validate mathematical and scientific content
- Check content coherence and relevance

**Key Methods:**
```python
class ContentValidator:
    def validate_mcq_answers(self, mcqs: List[MCQ], source_text: str) -> List[ValidationResult]
    def check_factual_accuracy(self, generated_content: str, source_text: str) -> bool
    def validate_mathematical_content(self, content: str) -> bool
    def assess_content_coherence(self, content: str) -> float
```

## Data Models

### Core Data Structures

```python
@dataclass
class UploadedDocument:
    id: str
    filename: str
    file_type: str
    file_size: int
    upload_timestamp: datetime
    extracted_text: str
    processing_status: ProcessingStatus

@dataclass
class StudyMaterial:
    document_id: str
    summary: str
    study_notes: StudyNotes
    mcqs: List[MCQ]
    short_questions: List[ShortQuestion]
    language: str
    generation_timestamp: datetime

@dataclass
class MCQ:
    question: str
    options: List[str]
    correct_answer: int
    explanation: str
    difficulty_level: str

@dataclass
class ShortQuestion:
    question: str
    sample_answer: str
    key_points: List[str]
    difficulty_level: str

@dataclass
class StudyNotes:
    title: str
    sections: List[NoteSection]
    key_concepts: List[str]
    formulas: List[str]

@dataclass
class NoteSection:
    heading: str
    content: str
    bullet_points: List[str]
    subsections: List['NoteSection']
```

### Processing Pipeline

```python
class ProcessingPipeline:
    def __init__(self):
        self.doc_processor = DocumentProcessor()
        self.ai_generator = AIContentGenerator()
        self.lang_processor = LanguageProcessor()
        self.validator = ContentValidator()
    
    def process_document(self, uploaded_file: UploadedFile, language_preference: str) -> StudyMaterial:
        # Extract text from document
        extracted_text = self.doc_processor.extract_text(uploaded_file.path, uploaded_file.type)
        
        # Generate content in English first
        summary = self.ai_generator.generate_summary(extracted_text, "english")
        notes = self.ai_generator.create_study_notes(extracted_text, "english")
        mcqs = self.ai_generator.generate_mcqs(extracted_text, 10, "english")
        short_questions = self.ai_generator.generate_short_questions(extracted_text, 5, "english")
        
        # Apply language processing
        if language_preference == "hinglish":
            summary = self.lang_processor.generate_hinglish(summary)
            notes = self.lang_processor.process_study_notes_hinglish(notes)
            mcqs = self.lang_processor.process_mcqs_hinglish(mcqs)
            short_questions = self.lang_processor.process_questions_hinglish(short_questions)
        
        # Validate content quality
        validation_results = self.validator.validate_all_content(
            summary, notes, mcqs, short_questions, extracted_text
        )
        
        return StudyMaterial(
            document_id=uploaded_file.id,
            summary=summary,
            study_notes=notes,
            mcqs=mcqs,
            short_questions=short_questions,
            language=language_preference,
            generation_timestamp=datetime.now()
        )
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Document Processing Round Trip
*For any* valid document (PDF, image, or text file), the system should successfully extract text content that preserves the essential information from the original document
**Validates: Requirements 1.1, 1.2, 1.3**

### Property 2: Error Handling Consistency  
*For any* invalid input (oversized files, corrupted files, processing failures), the system should respond with appropriate error messages and maintain system stability without data loss
**Validates: Requirements 1.4, 1.5, 2.4, 8.5, 9.3**

### Property 3: Content Summarization Preservation
*For any* successfully processed document, generated summaries should contain key concepts and technical terms from the source material while being more concise than the original
**Validates: Requirements 2.1, 2.2**

### Property 4: Study Notes Structure and Quality
*For any* generated study notes, the content should be organized with clear headings and bullet points, emphasize key concepts relevant for exam preparation, and maintain technical accuracy
**Validates: Requirements 3.1, 3.2, 3.3, 3.4**

### Property 5: MCQ Generation Completeness
*For any* generated multiple choice question, it should have exactly one correct answer, three plausible distractors, grammatically consistent options, and clear indication of the correct answer
**Validates: Requirements 4.1, 4.2, 4.4**

### Property 6: Question Coverage and Quality
*For any* set of generated questions (MCQ or short answer), they should cover different difficulty levels, focus on conceptual understanding, and include appropriate answer guidelines or explanations
**Validates: Requirements 4.3, 5.1, 5.2, 5.3, 5.4**

### Property 7: Hinglish Language Consistency
*For any* content generated in Hinglish mode, the output should consistently use Hindi for common concepts and English for technical terms, maintaining the same mixing pattern throughout all generated materials
**Validates: Requirements 6.1, 6.2, 6.3**

### Property 8: Language Mode Compliance
*For any* specified language preference (English, Hindi, or Hinglish), all generated content should comply with the requested language mode and display properly with appropriate encoding
**Validates: Requirements 6.4, 6.5**

### Property 9: Factual Accuracy Preservation
*For any* generated content (summaries, notes, questions, answers), factual information, mathematical formulas, and scientific terms should remain accurate and consistent with the source material
**Validates: Requirements 7.1, 7.2, 7.3, 7.4**

### Property 10: User Interface Responsiveness
*For any* user interaction (file upload, content generation, error scenarios), the system should provide appropriate feedback, progress indicators, and maintain organized content display with download options
**Validates: Requirements 8.2, 8.3, 8.4**

### Property 11: Performance and Concurrency
*For any* document under 10MB processed by the system, completion should occur within 2 minutes, and concurrent user access should not degrade individual user performance
**Validates: Requirements 9.1, 9.2, 9.4**

## Error Handling

### Error Categories and Responses

**File Processing Errors:**
- **Invalid File Format**: Return specific error message listing supported formats (PDF, JPG, PNG, TXT)
- **File Size Exceeded**: Display clear size limit (10MB) and suggest compression options
- **Corrupted Files**: Provide diagnostic information and retry suggestions
- **OCR Failures**: Offer manual text input option as fallback
- **Processing Timeout**: Handle documents that exceed 2-minute processing limit with appropriate user notification

**AI Generation Errors:**
- **API Rate Limits**: Implement exponential backoff and queue management
- **Content Generation Failures**: Fallback to simpler generation methods or cached responses
- **Language Processing Errors**: Default to English output with error notification

**System Errors:**
- **Memory Limitations**: Implement chunked processing for large documents
- **Network Failures**: Retry mechanisms with user notification
- **Database Errors**: Graceful degradation with local storage fallback

### Error Recovery Strategies

```python
class ErrorHandler:
    def handle_processing_error(self, error: ProcessingError, context: ProcessingContext) -> ErrorResponse:
        if error.type == "file_too_large":
            return ErrorResponse(
                message="File size exceeds 10MB limit. Please compress or split the document.",
                suggested_actions=["Compress PDF", "Split into smaller files", "Use text extraction tool"],
                retry_possible=True
            )
        elif error.type == "ocr_failed":
            return ErrorResponse(
                message="Unable to extract text from image. Please ensure image is clear and contains readable text.",
                suggested_actions=["Upload higher quality image", "Try different file format", "Manual text input"],
                retry_possible=True,
                fallback_option="manual_input"
            )
        # Additional error handling patterns...
```

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests:**
- Specific examples and edge cases for each component
- Integration points between services
- Error condition handling and recovery
- User interface interactions and workflows

**Property-Based Tests:**
- Universal properties that hold across all inputs
- Comprehensive input coverage through randomization
- Minimum 100 iterations per property test
- Each test tagged with corresponding design property

### Property-Based Testing Configuration

**Testing Framework**: Hypothesis (Python) for property-based testing
**Test Configuration:**
- Minimum 100 iterations per property test
- Custom generators for educational content, file types, and language patterns
- Shrinking enabled for minimal failing examples

**Test Tagging Format:**
```python
@given(document=educational_document_strategy())
def test_document_processing_round_trip(document):
    """
    Feature: vidya-ai, Property 1: Document Processing Round Trip
    For any valid document, text extraction should preserve essential information
    """
    # Test implementation
```

### Testing Categories

**Document Processing Tests:**
- File format validation and text extraction accuracy
- OCR quality assessment with known text samples
- Performance testing with various file sizes
- Error handling for corrupted or invalid files

**AI Content Generation Tests:**
- Summary quality and key concept preservation
- Study notes structure and educational value
- Question generation accuracy and difficulty distribution
- Language processing consistency and accuracy

**Integration Tests:**
- End-to-end document processing workflows
- Multi-language content generation pipelines
- Error recovery and system stability
- Concurrent user scenarios and performance

**User Interface Tests:**
- File upload and progress indication
- Content display and organization
- Download and save functionality
- Error message clarity and actionability

### Quality Metrics

**Content Quality Metrics:**
- Summary coherence score (0.0-1.0)
- Technical term preservation rate (percentage)
- Question difficulty distribution balance
- Language consistency score for Hinglish content

**Performance Metrics:**
- Processing time per document size
- Concurrent user capacity
- Error recovery success rate
- User interface responsiveness

**Accuracy Metrics:**
- Factual accuracy preservation rate
- Mathematical formula correctness
- MCQ answer validation success rate
- Source content relevance score