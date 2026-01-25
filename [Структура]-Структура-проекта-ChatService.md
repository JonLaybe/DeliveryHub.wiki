        ChatService
        │
        ├── ChatService.API
        │   ├── Controllers
        │   │   └── ConversationsController.cs
        │   ├── Hubs
        │   │   └── ChatHub.cs (позже)
        │   └── Program.cs
        │
        ├── ChatService.Application
        │   ├── Services
        │   │   ├── IConversationService.cs
        │   │   └── ConversationService.cs
        │   └── DTOs
        │       └── CreateConversationRequest.cs
        │
        ├── ChatService.Domain
        │   ├── Entities
        │   │   ├── Conversation.cs
        │   │   └── Message.cs
        │   └── Enums
        │       ├── ConversationStatus.cs
        │       └── SenderRole.cs
        │
        ├── ChatService.Infrastructure
        │   ├── Persistence
        │   │   └── ChatDbContext.cs
        │   └── Repositories
        │       ├── IConversationRepository.cs
        │       └── ConversationRepository.cs