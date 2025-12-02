NestJS Enterprise Code Writing Pattern & Architecture Guide

**Based on PlutoMoneyQuant System Architecture**

---

## Table of Contents

1. [Project Structure](#1-project-structure)
2. [Module Architecture](#2-module-architecture)
3. [Layer Separation & Responsibilities](#3-layer-separation--responsibilities)
4. [File Naming Conventions](#4-file-naming-conventions)
5. [Database Layer (DAO Pattern)](#5-database-layer-dao-pattern)
6. [Schema Design Patterns](#6-schema-design-patterns)
7. [Service Layer Patterns](#7-service-layer-patterns)
8. [Controller Layer Patterns](#8-controller-layer-patterns)
9. [DTOs & Validation](#9-dtos--validation)
10. [Configuration Management](#10-configuration-management)
11. [Authentication & Authorization](#11-authentication--authorization)
12. [Middleware & Interceptors](#12-middleware--interceptors)
13. [Logging Strategy](#13-logging-strategy)
14. [Error Handling](#14-error-handling)
15. [Constants & Enums](#15-constants--enums)
16. [Utilities Organization](#16-utilities-organization)
17. [Dependency Injection](#17-dependency-injection)
18. [Testing Strategy](#18-testing-strategy)
19. [Code Quality Standards](#19-code-quality-standards)
20. [Best Practices Checklist](#20-best-practices-checklist)

---

## 1. Project Structure

### Root Level Structure
```
project-root/
├── src/                          # Source code
│   ├── app/                      # Root application module
│   ├── auth/                     # Global auth (guards, decorators)
│   ├── config/                   # Configuration files
│   ├── const/                    # Application constants
│   ├── database/                 # Database configuration & base DAO
│   ├── enums/                    # Shared enums
│   ├── middlewares/              # Global middlewares
│   ├── modules/                  # Feature modules
│   ├── utils/                    # Utility functions
│   └── main.ts                   # Application entry point
├── dist/                         # Build output
├── node_modules/                 # Dependencies
├── test/                         # E2E tests
├── .env / dev.env               # Environment variables
├── .eslintrc.js                 # ESLint configuration
├── .gitignore                   # Git ignore rules
├── nest-cli.json                # NestJS CLI config
├── package.json                 # Dependencies & scripts
├── tsconfig.json                # TypeScript configuration
└── README.md                    # Documentation
```

### Module Structure (Feature Module)
```
modules/
└── feature-name/                 # e.g., scoring, portfolio-allocation
    ├── controllers/              # HTTP endpoints
    │   └── feature.controller.ts
    ├── services/                 # Business logic
    │   ├── feature.service.ts
    │   ├── feature-orchestration.service.ts
    │   └── helper.service.ts
    ├── dao/                      # Data Access Objects
    │   └── feature.dao.ts
    ├── schemas/                  # Mongoose schemas
    │   └── feature.schema.ts
    ├── dtos/                     # Data Transfer Objects
    │   ├── create-feature.dto.ts
    │   └── update-feature.dto.ts
    ├── types/                    # TypeScript types/interfaces
    │   └── feature.types.ts
    ├── weights/                  # Business logic data (if applicable)
    │   └── feature-weights.ts
    └── feature.module.ts         # Module definition
```

---

## 2. Module Architecture

### Dynamic Module Pattern with `forRoot()`

**Always use the Dynamic Module pattern for reusability and better dependency management.**

```typescript
import { DynamicModule, Module } from '@nestjs/common';
import { MongooseModule } from '@nestjs/mongoose';

@Module({})
export class FeatureModule {
  static forRoot(): DynamicModule {
    return {
      module: FeatureModule,
      imports: [
        // Register schemas
        MongooseModule.forFeature([
          { name: FeatureModel.name, schema: FeatureSchema },
          { name: RelatedModel.name, schema: RelatedSchema },
        ]),
        // Import other required modules
        DatabaseModule.forRoot(),
        LoggerModule.forRoot(),
      ],
      controllers: [FeatureController],
      providers: [
        // DAOs
        FeatureDAO,
        RelatedDAO,
        // Services
        FeatureService,
        FeatureOrchestrationService,
        HelperService,
      ],
      exports: [
        // Export for use in other modules
        FeatureService,
        FeatureDAO,
      ],
    };
  }
}
```

### Module Import Order

**Follow this order for clean module organization:**

```typescript
imports: [
  // 1. Schema registrations (MongooseModule.forFeature)
  MongooseModule.forFeature([...]),
  
  // 2. Core/Infrastructure modules
  DatabaseModule.forRoot(),
  LoggerModule.forRoot(),
  
  // 3. External/Third-party modules
  HttpModule,
  BullModule.registerQueue(...),
  
  // 4. Internal feature modules
  ScoringModule.forRoot(),
  PortfolioModule.forRoot(),
],
```

---

## 3. Layer Separation & Responsibilities

### Architectural Layers

```
┌─────────────────────────────────────────┐
│         Controller Layer                │  ← HTTP/Request handling
│  (Routing, Guards, DTOs, Validation)    │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│         Service Layer                   │  ← Business Logic
│  (Orchestration, Business Rules)        │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│         DAO Layer                       │  ← Data Access
│  (Database Operations, Queries)         │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│         Schema/Model Layer              │  ← Data Structure
│  (Mongoose Schemas, Indexes)            │
└─────────────────────────────────────────┘
```

### Responsibility Matrix

| Layer | Responsibilities | NOT Responsible For |
|-------|-----------------|---------------------|
| **Controller** | - Route definition<br>- Request/Response mapping<br>- Input validation (DTOs)<br>- Guard application<br>- HTTP status codes | - Business logic<br>- Database queries<br>- Data transformation |
| **Service** | - Business logic<br>- Orchestration<br>- Data transformation<br>- Calling multiple DAOs<br>- Error handling | - HTTP concerns<br>- Direct database queries<br>- Schema definitions |
| **DAO** | - CRUD operations<br>- Custom queries<br>- Aggregations<br>- Database transactions | - Business logic<br>- HTTP concerns<br>- Complex orchestration |
| **Schema** | - Data structure<br>- Validation rules<br>- Indexes<br>- Virtual fields | - Business logic<br>- Data access logic |

---

## 4. File Naming Conventions

### Universal Rules
- **Use kebab-case** for all file names
- **Use descriptive names** that clearly indicate purpose
- **Include layer suffix** for clarity

### Naming Patterns

| File Type | Pattern | Example |
|-----------|---------|---------|
| Module | `feature-name.module.ts` | `scoring.module.ts` |
| Controller | `feature-name.controller.ts` | `scoring.controller.ts` |
| Service | `feature-name.service.ts` | `scoring-engine.service.ts` |
| DAO | `model-name.dao.ts` | `mf-scores.dao.ts` |
| Schema | `model-name.schema.ts` | `mf-scores.schema.ts` |
| DTO | `action-entity.dto.ts` | `create-user.dto.ts` |
| Guard | `feature-name.guard.ts` | `auth.guard.ts` |
| Middleware | `feature-name.middleware.ts` | `logger.middleware.ts` |
| Enum | `category.enum.ts` | `fund-status.enum.ts` |
| Type | `feature-name.types.ts` | `allocation.types.ts` |
| Util | `purpose.util.ts` | `date.util.ts` |
| Constant | `constant.ts` | `constant.ts` |
| Config | `feature.config.ts` | `database.config.ts` |

---

## 5. Database Layer (DAO Pattern)

### Base DAO Pattern

**Create a generic base DAO for common operations:**

```typescript
// src/database/database.dao.ts
import {
  DeleteResult,
  MongooseUpdateQueryOptions,
  QueryOptions,
  RootFilterQuery,
  Types,
  UpdateQuery,
  UpdateWriteOpResult,
} from 'mongoose';
import { Model, Document } from 'mongoose';

export abstract class BaseDAO<T extends Document> {
  constructor(protected readonly model: Model<T>) {}

  async create(item: T): Promise<T> {
    return this.model.create(item);
  }

  async read(id: string): Promise<T | null> {
    return this.model.findById(id).exec();
  }

  async updateById(id: string, item: UpdateQuery<T>): Promise<T | null> {
    return this.model.findByIdAndUpdate(new Types.ObjectId(id), item, { new: true }).exec();
  }

  async delete(id: string): Promise<DeleteResult> {
    return this.model.deleteOne({ _id: id }).exec();
  }

  async count(): Promise<number> {
    return this.model.countDocuments().exec();
  }

  async aggregate(pipeline: any[]): Promise<any[]> {
    return this.model.aggregate(pipeline).exec();
  }

  async findById(id: string): Promise<T | null> {
    return this.model.findById(new Types.ObjectId(id)).exec();
  }

  async findOne(condition: RootFilterQuery<T> = {}): Promise<T | null> {
    return this.model.findOne(condition).exec();
  }

  async findAll(
    condition: RootFilterQuery<T> = {},
    projection: Record<string, unknown> = {},
    options?: QueryOptions<T>,
  ): Promise<Array<T>> {
    return this.model.find(condition, projection, options).exec();
  }

  async updateOne(
    condition: RootFilterQuery<T> = {},
    item: UpdateQuery<T>,
    options?: MongooseUpdateQueryOptions<T>,
  ): Promise<UpdateWriteOpResult> {
    return this.model.updateOne(condition, item, options).exec();
  }

  async findByIdAndUpdate(
    id: string,
    item: UpdateQuery<T>,
    options?: MongooseUpdateQueryOptions<T>,
  ): Promise<T | null> {
    return this.model.findByIdAndUpdate(new Types.ObjectId(id), item, options).exec();
  }

  async findOneAndUpdate(
    condition: RootFilterQuery<T> = {},
    item: UpdateQuery<T>,
    options?: MongooseUpdateQueryOptions<T>,
  ): Promise<T | null> {
    return this.model.findOneAndUpdate(condition, item, options).exec();
  }

  async countDocuments(condition: RootFilterQuery<T> = {}): Promise<number> {
    return this.model.countDocuments(condition).exec();
  }

  async insertMany(items: T[]): Promise<T[]> {
    return this.model.insertMany(items);
  }
}
```

### Implementing Specific DAOs

```typescript
// src/modules/scoring/dao/mf-scores.dao.ts
import { Injectable, Logger } from '@nestjs/common';
import { InjectModel } from '@nestjs/mongoose';
import { Model } from 'mongoose';
import { BaseDAO } from 'src/database/database.dao';
import { MfScores } from '../schemas/mf-scores.schema';
import { FundDistributionType } from '../../../enums';

@Injectable()
export class MfScoresDao extends BaseDAO<MfScores> {
  private readonly logger = new Logger(MfScoresDao.name);

  constructor(
    @InjectModel(MfScores.name)
    protected readonly model: Model<MfScores>,
  ) {
    super(model);
  }

  // Custom query methods specific to this DAO
  async findBySubCategoryAndMonthYear(
    subCategory: string,
    monthYear: string,
    fundDistributionType: FundDistributionType,
  ): Promise<MfScores | null> {
    return this.findOne({
      sub_category: subCategory,
      month_year: monthYear,
      fund_distribution_type: fundDistributionType,
    });
  }

  async findLatestBySubCategory(
    subCategory: string,
    fundDistributionType: FundDistributionType,
  ): Promise<MfScores | null> {
    return this.model
      .findOne({
        sub_category: subCategory,
        fund_distribution_type: fundDistributionType,
      })
      .sort({ createdAt: -1 })
      .exec();
  }

  // Complex aggregations
  async findLatestScoresAllSubCategories(
    fundDistributionType?: FundDistributionType
  ): Promise<MfScores[]> {
    const matchQuery: any = {};
    
    if (fundDistributionType) {
      matchQuery.fund_distribution_type = fundDistributionType;
    }

    return this.aggregate([
      ...(fundDistributionType ? [{ $match: matchQuery }] : []),
      { $sort: { createdAt: -1 } },
      {
        $group: {
          _id: { 
            sub_category: '$sub_category', 
            fund_distribution_type: '$fund_distribution_type' 
          },
          latestDoc: { $first: '$$ROOT' },
        },
      },
      { $replaceRoot: { newRoot: '$latestDoc' } },
    ]);
  }
}
```

### DAO Best Practices

1. **✅ Single Responsibility**: Each DAO handles ONE model/collection
2. **✅ Extend BaseDAO**: Inherit common operations
3. **✅ Custom Methods**: Add domain-specific query methods
4. **✅ Logging**: Log important operations
5. **✅ Type Safety**: Use proper TypeScript types
6. **❌ No Business Logic**: Keep business logic in services
7. **❌ No HTTP Concerns**: Don't handle requests/responses

---

## 6. Schema Design Patterns

### Mongoose Schema Structure

```typescript
// src/modules/scoring/schemas/mf-scores.schema.ts
import { Prop, Schema, SchemaFactory } from '@nestjs/mongoose';
import { Document, Types } from 'mongoose';
import { COLLECTION_NAMES } from '../../../database/database.models';
import { FundDistributionType } from '../../../enums';

// Nested Schema (without _id)
@Schema({ _id: false })
export class ParameterStats {
  @Prop({ required: true, type: Number })
  mean: number;

  @Prop({ required: true, type: Number })
  stdev: number;
}

export const ParameterStatsSchema = SchemaFactory.createForClass(ParameterStats);

// Main Schema
@Schema({
  collection: COLLECTION_NAMES.MF_SCORES,
  timestamps: { createdAt: true, updatedAt: false },
})
export class MfScores extends Document {
  @Prop({ required: true, index: true, trim: true })
  sub_category: string;

  @Prop({ required: true, index: true, trim: true })
  asset_class: string;

  @Prop({ required: true, index: true })
  month_year: string;

  @Prop({ required: true, enum: FundDistributionType, index: true })
  fund_distribution_type: FundDistributionType;

  @Prop({ required: true, type: String, index: true })
  rule_set_version: string;

  // Nested subdocuments
  @Prop({ type: ParameterStatsSchema })
  stats: ParameterStats;

  // Array of nested documents
  @Prop({ type: [ParameterStatsSchema], default: [] })
  historical_stats: ParameterStats[];

  // References to other collections
  @Prop({ required: true, type: Types.ObjectId, ref: 'MfSchemeTrackRecord' })
  fund_id: Types.ObjectId;

  // Map type for dynamic keys
  @Prop({ type: Map, of: Number })
  points: Map<string, number>;

  // Object type for flexible structure
  @Prop({ type: Object })
  raw_values: Record<string, any>;

  // Enum validation
  @Prop({ default: 'completed', enum: ['processing', 'completed', 'failed'] })
  status: string;

  // Metadata
  @Prop({ type: Number })
  processing_time_ms?: number;
}

export const MfScoresSchema = SchemaFactory.createForClass(MfScores);

// Indexes for query optimization
MfScoresSchema.index({ 
  sub_category: 1, 
  month_year: 1, 
  fund_distribution_type: 1, 
  rule_set_version: 1 
});
MfScoresSchema.index({ asset_class: 1, month_year: 1 });
MfScoresSchema.index({ 'funds_data.fund_id': 1, month_year: -1 });
```

### Schema Design Rules

1. **Collection Name**: Store in centralized `COLLECTION_NAMES` constant
2. **Timestamps**: Enable if tracking create/update times
3. **Indexes**: Define based on query patterns
4. **Validation**: Use built-in Mongoose validators
5. **References**: Use `Types.ObjectId` for relationships
6. **Enums**: Import from shared enum files
7. **Nested Documents**: Use `@Schema({ _id: false })` for subdocuments
8. **Default Values**: Set sensible defaults

---

## 7. Service Layer Patterns

### Service Structure

```typescript
// src/modules/scoring/services/scoring.service.ts
import { Injectable, Logger, NotFoundException } from '@nestjs/common';
import { MfScoresDao } from '../dao/mf-scores.dao';
import { ScoringStatusDao } from '../dao/scoring-status.dao';
import { FundDistributionType } from '../../../enums';

@Injectable()
export class ScoringService {
  private readonly logger = new Logger(ScoringService.name);

  constructor(
    private readonly mfScoresDao: MfScoresDao,
    private readonly scoringStatusDao: ScoringStatusDao,
    // Inject other dependencies
  ) {}

  // Public interface methods
  async getRankings(
    subCategory: string,
    riskProfile: string,
    fundDistributionType: FundDistributionType,
    monthYear?: string,
    page: number = 1,
    pageSize: number = 25,
  ) {
    // Input validation
    const validProfiles = [
      'Aggressive Explorer',
      'Balanced Achiever',
      'Conservative Guardian',
      'Safety Seeker'
    ];
    
    if (!validProfiles.includes(riskProfile)) {
      throw new Error(`Invalid risk profile. Must be one of: ${validProfiles.join(', ')}`);
    }

    if (page < 1 || pageSize < 1 || pageSize > 1000) {
      throw new Error('Invalid pagination parameters');
    }

    // Business logic
    const result = await this.mfScoresDao.findScoresByRiskProfilePaginated(
      subCategory,
      riskProfile,
      fundDistributionType,
      page,
      pageSize,
      monthYear,
    );

    if (!result) {
      throw new NotFoundException(
        `No scoring data found for sub-category: ${subCategory}`
      );
    }

    // Transform and return
    return {
      success: true,
      sub_category: result.sub_category,
      asset_class: result.asset_class,
      risk_profile: result.risk_profile,
      pagination: result.pagination,
      rankings: result.scores.map((fund) => ({
        rank: fund.rank,
        fund_id: fund.fund_id.toString(),
        fund_name: fund.fund_name,
        composite_score: fund.composite_score,
      })),
    };
  }

  // Private helper methods
  private validateInput(input: any): void {
    // Validation logic
  }

  private transformData(data: any): any {
    // Transformation logic
  }
}
```

### Orchestration Service Pattern

**For complex workflows spanning multiple services:**

```typescript
// src/modules/scoring/services/scoring-orchestration.service.ts
import { Injectable, Logger } from '@nestjs/common';
import { DataCompletenessService } from './data-completeness.service';
import { ScoringEngineService } from './scoring-engine.service';
import { ScoringStatusService } from './scoring-status.service';

@Injectable()
export class ScoringOrchestrationService {
  private readonly logger = new Logger(ScoringOrchestrationService.name);

  constructor(
    private readonly dataCompleteness: DataCompletenessService,
    private readonly scoringEngine: ScoringEngineService,
    private readonly scoringStatus: ScoringStatusService,
  ) {}

  async executeFullScoringWorkflow(monthYear: string) {
    this.logger.log(`🚀 Starting full scoring workflow for ${monthYear}`);

    // Step 1: Check data completeness
    const readySubCategories = await this.dataCompleteness
      .getSubCategoriesReadyForScoring(monthYear);

    // Step 2: Process each sub-category
    const results = [];
    for (const subCategory of readySubCategories) {
      try {
        const result = await this.scoringEngine.processSubCategory(
          subCategory,
          monthYear
        );
        results.push(result);
      } catch (error) {
        this.logger.error(`Failed to process ${subCategory}`, error);
      }
    }

    // Step 3: Update status
    await this.scoringStatus.updateMonthStatus(monthYear, 'completed');

    return {
      success: true,
      processed: results.length,
      failed: readySubCategories.length - results.length,
    };
  }
}
```

### Service Best Practices

1. **✅ Single Responsibility**: Each service handles one domain
2. **✅ Dependency Injection**: Inject DAOs and other services
3. **✅ Logging**: Log important operations and errors
4. **✅ Error Handling**: Use NestJS exceptions
5. **✅ Validation**: Validate inputs early
6. **✅ Transformation**: Transform data for consumers
7. **❌ No Direct DB Access**: Always use DAOs
8. **❌ No HTTP Logic**: Keep HTTP concerns in controllers

---

## 8. Controller Layer Patterns

### Controller Structure

```typescript
// src/modules/scoring/controllers/scoring.controller.ts
import {
  Controller,
  Post,
  Get,
  Delete,
  Body,
  Param,
  Query,
  Logger,
  HttpException,
  HttpStatus,
  UseGuards,
} from '@nestjs/common';
import { AuthGuard } from '@src/auth/auth.guard';
import { AuthKeyGuard } from '@src/auth/auth-key.guard';
import { ScoringService } from '../services/scoring.service';
import { FundDistributionType } from '../../../enums';

@Controller('/api/v1/scoring')
export class ScoringController {
  private readonly logger = new Logger(ScoringController.name);

  constructor(
    private readonly scoringService: ScoringService,
  ) {}

  // POST endpoint with guard and body validation
  @Post('/trigger')
  @UseGuards(AuthKeyGuard)
  async triggerScoring(@Body('month_year') monthYear?: string) {
    try {
      const targetMonthYear = monthYear || this.getCurrentMonthYear();
      this.logger.log(`🚀 Manual scoring trigger for ${targetMonthYear}`);

      const result = await this.scoringService.processScoring(targetMonthYear);

      return {
        success: result.success,
        message: result.success 
          ? 'Scoring completed successfully' 
          : 'Scoring completed with errors',
        month_year: targetMonthYear,
        results: result,
      };
    } catch (error) {
      this.logger.error(`❌ Scoring trigger failed: ${error.message}`, error.stack);
      throw new HttpException(
        {
          success: false,
          message: 'Scoring failed',
          error: error.message,
        },
        HttpStatus.INTERNAL_SERVER_ERROR,
      );
    }
  }

  // GET endpoint with path and query parameters
  @Get('/rankings/:subCategory/:riskProfile')
  @UseGuards(AuthGuard)
  async getRankings(
    @Param('subCategory') subCategory: string,
    @Param('riskProfile') riskProfile: string,
    @Query('fund_distribution_type') fundDistributionType?: FundDistributionType,
    @Query('month_year') monthYear?: string,
    @Query('page') pageStr?: string,
    @Query('page_size') pageSizeStr?: string,
  ) {
    try {
      const distributionType = fundDistributionType || FundDistributionType.Regular;
      const page = pageStr ? parseInt(pageStr, 10) : 1;
      const pageSize = pageSizeStr ? parseInt(pageSizeStr, 10) : 25;

      // Input validation
      if (isNaN(page) || page < 1) {
        throw new HttpException(
          {
            success: false,
            message: 'Invalid page number. Must be a positive integer.',
          },
          HttpStatus.BAD_REQUEST,
        );
      }

      if (isNaN(pageSize) || pageSize < 1 || pageSize > 1000) {
        throw new HttpException(
          {
            success: false,
            message: 'Invalid page_size. Must be between 1 and 1000.',
          },
          HttpStatus.BAD_REQUEST,
        );
      }

      return await this.scoringService.getRankings(
        subCategory,
        riskProfile,
        distributionType,
        monthYear,
        page,
        pageSize,
      );
    } catch (error) {
      if (error instanceof HttpException) throw error;

      this.logger.error(`❌ Failed to get rankings: ${error.message}`);
      throw new HttpException(
        {
          success: false,
          message: 'Failed to retrieve rankings',
          error: error.message,
        },
        error.status || HttpStatus.INTERNAL_SERVER_ERROR,
      );
    }
  }

  // DELETE endpoint with guard
  @Delete('/rules/:version')
  @UseGuards(AuthKeyGuard)
  async deleteScoringRules(@Param('version') version: string) {
    try {
      this.logger.log(`🗑️  Admin request to delete scoring rules version: ${version}`);

      const result = await this.scoringService.deleteRules(version);

      return {
        ...result,
        message: `✅ ${result.message}`,
      };
    } catch (error) {
      this.logger.error(`❌ Failed to delete scoring rules: ${error.message}`, error.stack);
      throw new HttpException(
        {
          success: false,
          message: 'Failed to delete scoring rules',
          error: error.message,
        },
        HttpStatus.INTERNAL_SERVER_ERROR,
      );
    }
  }

  // Private helper methods
  private getCurrentMonthYear(): string {
    // Helper logic
    return 'November 2025';
  }
}
```

### Controller Best Practices

1. **Route Structure**: Use versioned API routes (`/api/v1/...`)
2. **Guards**: Apply guards at method level for fine-grained control
3. **Validation**: Validate and transform query/path parameters
4. **Error Handling**: Use try-catch with proper HTTP exceptions
5. **Logging**: Log important actions and errors
6. **Response Format**: Return consistent response structures
7. **Delegation**: Delegate all business logic to services
8. **Type Safety**: Use proper parameter types

---

## 9. DTOs & Validation

### DTO Structure with Validation

```typescript
// src/modules/portfolio-allocation/dtos/create-category-allocation.dto.ts
import { FundDistributionType } from '@src/enums';
import { Type } from 'class-transformer';
import {
  IsString,
  IsEnum,
  IsArray,
  ValidateNested,
  IsOptional,
  IsObject,
  IsNumber,
  Min,
  Max,
} from 'class-validator';

// Nested DTO
export class AllowedSubCategoriesDto {
  @IsString()
  category: string;

  @IsString()
  sub_category_name: string;
}

export class AssetPriorityDto {
  @IsNumber()
  @Min(0)
  @Max(100)
  equity: number;

  @IsNumber()
  @Min(0)
  @Max(100)
  debt: number;

  @IsNumber()
  @Min(0)
  @Max(100)
  money_market: number;

  @IsNumber()
  @Min(0)
  @Max(100)
  hybrid: number;

  @IsNumber()
  @Min(0)
  @Max(100)
  commodity: number;
}

// Main DTO
export class CreateCategoryAllocationDto {
  @IsString()
  rule_set_version: string;

  @IsOptional()
  @IsArray()
  @ValidateNested({ each: true })
  @Type(() => AllowedSubCategoriesDto)
  safety_seeker?: AllowedSubCategoriesDto[];

  @IsOptional()
  @IsArray()
  @ValidateNested({ each: true })
  @Type(() => AllowedSubCategoriesDto)
  conservative_guardian?: AllowedSubCategoriesDto[];

  @IsOptional()
  @IsObject()
  @ValidateNested()
  @Type(() => AssetPriorityDto)
  safety_seeker_asset_priority?: AssetPriorityDto;

  @IsEnum(FundDistributionType)
  fund_distribution_type: FundDistributionType;
}
```

### Login DTO Example

```typescript
// src/modules/auth/dtos/login.dto.ts
import { IsString, IsEmail, IsOptional, IsEnum, IsBoolean } from 'class-validator';
import { UserRole } from '../../users/database/users.schema';

export class LoginDto {
  @IsEmail()
  email: string;

  @IsString()
  password: string;
}

export class CreateUserWithPasswordDto {
  @IsString()
  name: string;

  @IsEmail()
  email: string;

  @IsString()
  password: string;

  @IsOptional()
  @IsString()
  firebaseUID?: string;

  @IsOptional()
  @IsBoolean()
  isActive?: boolean;

  @IsOptional()
  @IsEnum(UserRole)
  role?: UserRole;
}
```

### DTO Best Practices

1. **Validation Decorators**: Use class-validator decorators
2. **Nested Validation**: Use `@ValidateNested()` and `@Type()` for nested objects
3. **Optional Fields**: Mark with `@IsOptional()`
4. **Enum Validation**: Use `@IsEnum()` for enum fields
5. **Number Validation**: Use `@Min()`, `@Max()` for ranges
6. **String Validation**: Use `@IsString()`, `@IsEmail()`, etc.
7. **Array Validation**: Use `@IsArray()` with `each: true`
8. **Transformation**: Enable `transform: true` in ValidationPipe

---

## 10. Configuration Management

### Environment Variables Validation

```typescript
// src/config/env.validation.ts
import { plainToInstance } from 'class-transformer';
import {
  IsEnum,
  IsNotEmpty,
  IsNumber,
  IsString,
  Max,
  Min,
  validateSync,
} from 'class-validator';

enum Environment {
  Development = 'development',
  Production = 'production',
  Test = 'test',
  Local = 'local',
}

export class EnvironmentVariables {
  @IsEnum(Environment)
  NODE_ENV: Environment;

  @IsNumber()
  @Min(0)
  @Max(65535)
  PORT: number;

  @IsString()
  @IsNotEmpty()
  MONGO_URL: string;

  @IsString()
  @IsNotEmpty()
  JWT_SECRET: string;

  @IsString()
  @IsNotEmpty()
  X_API_KEY: string;

  @IsString()
  @IsNotEmpty()
  REDIS_URI: string;
}

export function validate(config: Record<string, unknown>) {
  const validatedConfig = plainToInstance(EnvironmentVariables, config, {
    enableImplicitConversion: true,
  });
  
  const errors = validateSync(validatedConfig, {
    skipMissingProperties: false,
  });

  if (errors.length > 0) {
    throw new Error(errors.toString());
  }
  
  Object.assign(process.env, { ...validatedConfig });
  return validatedConfig;
}
```

### Configuration Files Structure

```typescript
// src/config/database.config.ts
import { EnvironmentVariables } from './env.validation';

export type DatabaseConfig = {
  databaseUrl: string;
};

const envs = process.env as unknown as EnvironmentVariables;

const databaseConfig = (): DatabaseConfig => ({
  databaseUrl: envs.MONGO_URL,
});

export default databaseConfig;
```

```typescript
// src/config/index.ts
import authConfig, { AuthConfig } from './auth.config';
import cronConfig, { CronConfig } from './cron.config';
import databaseConfig, { DatabaseConfig } from './database.config';
import serverConfig, { ServerConfig } from './server.config';

export type Config = {
  auth: AuthConfig;
  cronConfig: CronConfig;
  database: DatabaseConfig;
  server: ServerConfig;
};

const config = (): Config => ({
  auth: authConfig(),
  cronConfig: cronConfig(),
  database: databaseConfig(),
  server: serverConfig(),
});

export default config;
```

### App Module Configuration

```typescript
// src/app/app.module.ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { MongooseModule } from '@nestjs/mongoose';
import { validate } from 'src/config/env.validation';

@Module({
  imports: [
    // Core Configuration
    ConfigModule.forRoot({
      envFilePath: ['.env', 'dev.env'],
      isGlobal: true,
      validate, // Validate environment variables on startup
    }),
    
    // MongoDB Connection
    MongooseModule.forRoot(process.env.MONGO_URL ?? ''),
    
    // Other modules...
  ],
})
export class AppModule {}
```

---

## 11. Authentication & Authorization

### JWT Auth Guard

```typescript
// src/auth/auth.guard.ts
import {
  CanActivate,
  ExecutionContext,
  Injectable,
  UnauthorizedException,
} from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import { Request } from 'express';
import config from 'src/config';
import { ServerConfig } from 'src/config/server.config';

@Injectable()
export class AuthGuard implements CanActivate {
  private readonly serverConfig: ServerConfig;
  
  constructor(private jwtService: JwtService) {
    this.serverConfig = config().server;
  }

  private extractTokenFromHeader(request: Request): string {
    return (request.headers['auth-token'] as string) ?? '';
  }

  async canActivate(context: ExecutionContext): Promise<boolean> {
    // Skip auth in local environment
    if (process.env.NODE_ENV === 'local') {
      // return true; // Uncomment for local dev
    }
    
    const request = context.switchToHttp().getRequest();
    const token = this.extractTokenFromHeader(request);
    
    if (!token) {
      throw new UnauthorizedException();
    }
    
    try {
      const payload = await this.jwtService.verifyAsync(token, {
        secret: this.serverConfig.jwtSecret,
      });
      
      // Attach user to request
      request['user'] = payload?.data.userId;
    } catch (err: any) {
      throw new UnauthorizedException();
    }
    
    return true;
  }
}
```

### API Key Guard

```typescript
// src/auth/auth-key.guard.ts
import {
  CanActivate,
  ExecutionContext,
  Injectable,
  UnauthorizedException,
} from '@nestjs/common';
import { Request } from 'express';
import config from 'src/config';
import { ServerConfig } from 'src/config/server.config';

@Injectable()
export class AuthKeyGuard implements CanActivate {
  private readonly serverConfig: ServerConfig;
  
  constructor() {
    this.serverConfig = config().server;
  }

  private extractTokenFromHeader(request: Request): string {
    return (request.headers['x-api-key'] as string) ?? '';
  }

  async canActivate(context: ExecutionContext): Promise<boolean> {
    if (process.env.NODE_ENV === 'local') {
      return true; // Skip in local
    }
    
    const request = context.switchToHttp().getRequest();
    const token = this.extractTokenFromHeader(request);
    
    if (!token || token !== this.serverConfig.xApiKey) {
      throw new UnauthorizedException();
    }

    return true;
  }
}
```

### Using Guards in Controllers

```typescript
import { Controller, Get, UseGuards } from '@nestjs/common';
import { AuthGuard } from '@src/auth/auth.guard';
import { AuthKeyGuard } from '@src/auth/auth-key.guard';

@Controller('/api/v1/resource')
export class ResourceController {
  // User authentication required
  @Get('/user-data')
  @UseGuards(AuthGuard)
  async getUserData() {
    // ...
  }

  // Admin API key required
  @Post('/admin-action')
  @UseGuards(AuthKeyGuard)
  async adminAction() {
    // ...
  }
}
```

---

## 12. Middleware & Interceptors

### Logger Middleware

```typescript
// src/middlewares/logger.middleware.ts
import { Injectable, NestMiddleware, HttpStatus } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';
import { LoggerProvider } from 'src/modules/logger/logger.provider';

const ERROR_CODES = [
  HttpStatus.UNAUTHORIZED,
  HttpStatus.BAD_REQUEST,
  HttpStatus.NOT_FOUND,
  HttpStatus.INTERNAL_SERVER_ERROR,
];

@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  private readonly logger = new LoggerProvider('HTTP');

  use(req: Request, res: Response, next: NextFunction): void {
    const { method, originalUrl } = req;
    const userAgent = req.get('user-agent') || '';

    res.on('finish', () => {
      const { statusCode } = res;
      const contentLength = res.get('content-length');
      const logStr = `${method} ${originalUrl} ${statusCode} ${contentLength} - ${userAgent}`;
      
      if (ERROR_CODES.includes(statusCode)) {
        this.logger.error(logStr, new Error('Response error').stack);
      } else {
        this.logger.log(`${logStr} Body: ${JSON.stringify(req.body)}`);
      }
    });

    next();
  }
}
```

### Applying Middleware

```typescript
// src/app/app.module.ts
import { MiddlewareConsumer, Module, NestModule } from '@nestjs/common';
import { LoggerMiddleware } from 'src/middlewares/logger.middleware';

@Module({
  // ...
})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer.apply(LoggerMiddleware).forRoutes('*'); // Apply to all routes
  }
}
```

---

## 13. Logging Strategy

### Custom Logger Provider

```typescript
// src/modules/logger/logger.provider.ts
import { Logger, LoggerService } from '@nestjs/common';

export class LoggerProvider extends Logger implements LoggerService {
  protected colorize(message: string, colorCode: string): string {
    if (process.env.NODE_ENV === 'local') return `${colorCode}${message}\x1b[0m`;
    return message;
  }

  log(message: any, context?: string | object) {
    const coloredMessage = this.colorize(message, '\x1b[35m'); // Magenta
    try {
      context = JSON.stringify(context);
    } catch {}
    if (context) super.log(coloredMessage + context);
    else super.log(coloredMessage);
  }

  warn(message: any, context?: string) {
    const coloredMessage = this.colorize(message, '\x1b[91m'); // Light red
    if (context) super.warn(coloredMessage, context);
    else super.warn(coloredMessage);
  }

  error(message: any, stack: any = '', context: string = '') {
    let msg = stack;
    if (stack?.response?.data) {
      msg = stack?.response?.data;
      try {
        msg = JSON.stringify(stack?.response?.data);
      } catch {}
    }
    const coloredMessage = this.colorize(message, '\x1b[31m'); // Red
    const coloredStack = this.colorize(msg, '\x1b[31m');
    if (context) super.error(coloredMessage, stack, context);
    else super.error(`${coloredMessage} ${coloredStack}`);
  }

  debug(message: any, context?: string) {
    const coloredMessage = this.colorize(message, '\x1b[34m'); // Blue
    if (context) super.debug(coloredMessage, context);
    else super.debug(coloredMessage);
  }

  verbose(message: any, context?: string) {
    const coloredMessage = this.colorize(message, '\x1b[36m'); // Cyan
    if (context) super.verbose(coloredMessage, context);
    else super.verbose(coloredMessage);
  }
}
```

### Using Logger in Services

```typescript
import { Injectable, Logger } from '@nestjs/common';
import { LoggerProvider } from 'src/modules/logger/logger.provider';

@Injectable()
export class MyService {
  private readonly logger = new LoggerProvider(MyService.name);

  async doSomething() {
    this.logger.log('✅ Operation started');
    
    try {
      // ... logic
      this.logger.log('✅ Operation completed successfully');
    } catch (error) {
      this.logger.error('❌ Operation failed', error.stack);
      throw error;
    }
  }
}
```

### Logging Best Practices

1. **Use Emojis**: Makes logs more scannable (✅ 🚀 ❌ 🔍 📊 🗑️)
2. **Context**: Always pass service/class name to Logger
3. **Error Stack**: Include error.stack in error logs
4. **Structured Data**: Log objects for better debugging
5. **Log Levels**: Use appropriate levels (log, warn, error, debug)

---

## 14. Error Handling

### Standard Error Handling Pattern

```typescript
import {
  HttpException,
  HttpStatus,
  NotFoundException,
  BadRequestException,
} from '@nestjs/common';

@Injectable()
export class MyService {
  private readonly logger = new Logger(MyService.name);

  async getResource(id: string) {
    try {
      const resource = await this.dao.findById(id);
      
      if (!resource) {
        throw new NotFoundException(`Resource with ID ${id} not found`);
      }
      
      return {
        success: true,
        data: resource,
      };
    } catch (error) {
      // Re-throw NestJS exceptions
      if (error instanceof HttpException) {
        throw error;
      }
      
      // Log and wrap unexpected errors
      this.logger.error(`Failed to get resource: ${error.message}`, error.stack);
      throw new HttpException(
        {
          success: false,
          message: 'Failed to retrieve resource',
          error: error.message,
        },
        HttpStatus.INTERNAL_SERVER_ERROR,
      );
    }
  }

  async validateInput(input: any) {
    if (!input.requiredField) {
      throw new BadRequestException('requiredField is missing');
    }
    
    if (input.value < 0 || input.value > 100) {
      throw new BadRequestException('value must be between 0 and 100');
    }
  }
}
```

### Controller Error Handling

```typescript
@Controller('/api/v1/resource')
export class ResourceController {
  private readonly logger = new Logger(ResourceController.name);

  @Get('/:id')
  async getResource(@Param('id') id: string) {
    try {
      return await this.service.getResource(id);
    } catch (error) {
      // Let NestJS exceptions pass through
      if (error instanceof HttpException) {
        throw error;
      }

      // Log unexpected errors
      this.logger.error(`Unexpected error: ${error.message}`, error.stack);
      
      // Return generic error
      throw new HttpException(
        {
          success: false,
          message: 'An unexpected error occurred',
          error: error.message,
        },
        HttpStatus.INTERNAL_SERVER_ERROR,
      );
    }
  }
}
```

### Standard Response Format

```typescript
// Success response
{
  success: true,
  data: { ... },
  message: "Operation completed successfully"
}

// Error response
{
  success: false,
  message: "Operation failed",
  error: "Detailed error message"
}

// Paginated response
{
  success: true,
  data: [ ... ],
  pagination: {
    current_page: 1,
    page_size: 25,
    total_items: 100,
    total_pages: 4,
    has_next: true,
    has_previous: false
  }
}
```

---

## 15. Constants & Enums

### Centralized Collection Names

```typescript
// src/database/database.models.ts
export const COLLECTION_NAMES = {
  // User & Auth
  USER_MODEL: 'user-model',
  CHALLENGE_MODEL: 'challenge-model',

  // Business Domain
  MF_SCORES: 'mf-scores',
  SCORING_STATUS: 'scoring-status',
  RULE_SET: 'rule-set',
  PLAN_INVESTORS: 'plan-investors',
  
  // Cron
  CRON_MODEL: 'cron-model',
};
```

### Business Constants

```typescript
// src/const/constant.ts
export const SafetySeeker = 'Safety Seeker';
export const ConservativeGuardian = 'Conservative Guardian';
export const BalancedAchiever = 'Balanced Achiever';
export const AggressiveExplorer = 'Aggressive Explorer';

// Time Horizon Buckets
export const LessThan1Year = 'lt_1y';
export const OneToThreeYears = 'y1-3';
export const ThreeToFiveYears = 'y3-5';
export const FiveToTenYears = 'y5-10';
export const TenPlusYears = 'y10+';

// Age Buckets
export const Below30 = 'lt_30y';
export const ThirtyToForty = 'y30-40';
export const FortyToFifty = 'y41-50';
export const FiftyToSixty = 'y51-60';
export const SixtyPlus = 'y60+';

// Rule Status
export const Active = 'active';
export const Deprecated = 'deprecated';
export const Draft = 'draft';

// Asset Classes
export const Equity = 'Equity';
export const Debt = 'Debt';
export const Hybrid = 'Hybrid';
export const Commodity = 'Commodity';
export const MoneyMarket = 'Money Market';

// Enums
export enum RuleStatus {
  ACTIVE = Active,
  DEPRECATED = Deprecated,
  DRAFT = Draft,
}

export enum AssetClass {
  EQUITY = Equity,
  DEBT = Debt,
  HYBRID = Hybrid,
  COMMODITY = Commodity,
  MONEY_MARKET = MoneyMarket,
}

export const MONTH_NAMES = [
  'January', 'February', 'March', 'April', 'May', 'June',
  'July', 'August', 'September', 'October', 'November', 'December',
] as const;
```

### Enums in Separate Files

```typescript
// src/enums/fund-category.enum.ts
export enum FundCategory {
  LARGE_CAP = 'Large Cap Equity',
  MID_CAP = 'Mid Cap Equity',
  SMALL_CAP = 'Small Cap Equity',
  FLEXI_CAP = 'Flexi-Cap / MultiCap',
  INDEX_ETF = 'Index / ETF',
  INTERNATIONAL = 'International Equity',
  HYBRID_CONSERVATIVE = 'Hybrid – Conservative',
  HYBRID_EQUITY = 'Hybrid – Equity-Oriented',
  DEBT_CORPORATE = 'Debt – Corporate',
  DEBT_SHORT = 'Debt – Short/Ultra Short',
  DEBT_BANKING_PSU = 'Debt – Banking / PSU',
  DEBT_GILT = 'Debt – Gilt',
}

export const FUND_CATEGORIES = Object.values(FundCategory);
```

```typescript
// src/enums/index.ts
export * from './fund-category.enum';
export * from './fund-status.enum';
export * from './scoring.enum';
export * from './status';
```

---

## 16. Utilities Organization

### Date Utilities

```typescript
// src/utils/date.util.ts

/**
 * Normalize date to start of month (UTC)
 */
export function normalizeToStartOfMonth(date: Date): Date {
  const normalized = new Date(date);
  normalized.setUTCDate(1);
  normalized.setUTCHours(0, 0, 0, 0);
  return normalized;
}

/**
 * Get first working day of month (skip weekends)
 */
export function getFirstWorkingDay(year: number, month: number): Date {
  const date = new Date(Date.UTC(year, month, 1));

  // If Saturday (6), move to Monday
  if (date.getUTCDay() === 6) {
    date.setUTCDate(date.getUTCDate() + 2);
  }
  // If Sunday (0), move to Monday
  else if (date.getUTCDay() === 0) {
    date.setUTCDate(date.getUTCDate() + 1);
  }

  return date;
}

/**
 * Format date to YYYY-MM-DD
 */
export function formatDate(date: Date): string {
  return date.toISOString().split('T')[0];
}

/**
 * Check if date is first day of month
 */
export function isFirstDayOfMonth(date: Date): boolean {
  return date.getUTCDate() === 1;
}
```

### General Utilities

```typescript
// src/utils/general.ts

/**
 * Sleep for specified milliseconds
 */
export const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));

/**
 * Retry async function with exponential backoff
 */
export async function retryWithBackoff<T>(
  fn: () => Promise<T>,
  maxRetries: number = 3,
  delayMs: number = 1000,
): Promise<T> {
  let lastError: Error;
  
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error;
      if (i < maxRetries - 1) {
        await sleep(delayMs * Math.pow(2, i));
      }
    }
  }
  
  throw lastError;
}

/**
 * Chunk array into smaller arrays
 */
export function chunkArray<T>(array: T[], chunkSize: number): T[][] {
  const chunks: T[][] = [];
  for (let i = 0; i < array.length; i += chunkSize) {
    chunks.push(array.slice(i, i + chunkSize));
  }
  return chunks;
}
```

---

## 17. Dependency Injection

### Constructor Injection (Recommended)

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class MyService {
  constructor(
    private readonly myDao: MyDAO,
    private readonly otherService: OtherService,
    private readonly externalService: ExternalService,
  ) {}

  async doSomething() {
    // All dependencies are available
    const data = await this.myDao.findAll();
    const processed = await this.otherService.process(data);
    return processed;
  }
}
```

### Module Provider Configuration

```typescript
@Module({
  imports: [
    MongooseModule.forFeature([
      { name: MyModel.name, schema: MySchema },
    ]),
  ],
  controllers: [MyController],
  providers: [
    // DAOs
    MyDAO,
    RelatedDAO,
    
    // Services
    MyService,
    HelperService,
    
    // External services
    ExternalService,
  ],
  exports: [
    // Export for use in other modules
    MyService,
    MyDAO,
  ],
})
export class MyModule {}
```

### Custom Providers

```typescript
@Module({
  providers: [
    // Class provider (default)
    MyService,
    
    // Value provider
    {
      provide: 'CONFIG',
      useValue: { apiKey: 'secret' },
    },
    
    // Factory provider
    {
      provide: 'DATABASE_CONNECTION',
      useFactory: async () => {
        return await createConnection();
      },
    },
    
    // Existing provider
    {
      provide: 'LOGGER',
      useExisting: LoggerProvider,
    },
  ],
})
export class MyModule {}
```

---

## 18. Testing Strategy

### Unit Test Structure

```typescript
// src/modules/scoring/services/scoring.service.spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { ScoringService } from './scoring.service';
import { MfScoresDao } from '../dao/mf-scores.dao';

describe('ScoringService', () => {
  let service: ScoringService;
  let mfScoresDao: MfScoresDao;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        ScoringService,
        {
          provide: MfScoresDao,
          useValue: {
            findAll: jest.fn(),
            findOne: jest.fn(),
            create: jest.fn(),
          },
        },
      ],
    }).compile();

    service = module.get<ScoringService>(ScoringService);
    mfScoresDao = module.get<MfScoresDao>(MfScoresDao);
  });

  it('should be defined', () => {
    expect(service).toBeDefined();
  });

  describe('getRankings', () => {
    it('should return rankings for valid input', async () => {
      const mockData = {
        sub_category: 'Large Cap',
        scores: [{ rank: 1, fund_name: 'Test Fund' }],
      };
      
      jest.spyOn(mfScoresDao, 'findOne').mockResolvedValue(mockData as any);

      const result = await service.getRankings('Large Cap', 'Aggressive Explorer', 'Direct');

      expect(result.success).toBe(true);
      expect(result.rankings).toBeDefined();
    });

    it('should throw NotFoundException when no data found', async () => {
      jest.spyOn(mfScoresDao, 'findOne').mockResolvedValue(null);

      await expect(
        service.getRankings('Invalid', 'Aggressive Explorer', 'Direct')
      ).rejects.toThrow();
    });
  });
});
```

### Integration Test Structure

```typescript
// test/scoring.e2e-spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { INestApplication } from '@nestjs/common';
import * as request from 'supertest';
import { AppModule } from './../src/app/app.module';

describe('ScoringController (e2e)', () => {
  let app: INestApplication;

  beforeEach(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    await app.init();
  });

  it('/api/v1/scoring/status (GET)', () => {
    return request(app.getHttpServer())
      .get('/api/v1/scoring/status')
      .expect(200)
      .expect((res) => {
        expect(res.body.success).toBe(true);
      });
  });

  afterAll(async () => {
    await app.close();
  });
});
```

---

## 19. Code Quality Standards

### ESLint Configuration

```javascript
// .eslintrc.js
module.exports = {
  parser: '@typescript-eslint/parser',
  parserOptions: {
    project: 'tsconfig.json',
    tsconfigRootDir: __dirname,
    sourceType: 'module',
  },
  plugins: ['@typescript-eslint/eslint-plugin', 'import'],
  extends: [
    'plugin:@typescript-eslint/recommended',
    'plugin:prettier/recommended',
  ],
  root: true,
  env: {
    node: true,
    jest: true,
  },
  ignorePatterns: ['.eslintrc.js'],
  rules: {
    '@typescript-eslint/interface-name-prefix': 'off',
    '@typescript-eslint/explicit-function-return-type': 'off',
    '@typescript-eslint/explicit-module-boundary-types': 'off',
    '@typescript-eslint/no-explicit-any': 'off',
    'prettier/prettier': [
      'error',
      {
        printWidth: 120,
      },
    ],
    // Member ordering
    '@typescript-eslint/member-ordering': [
      'error',
      {
        default: [
          'private-static-field',
          'private-instance-field',
          'constructor',
          'private-static-method',
          'private-instance-method',
          'protected-static-method',
          'protected-instance-method',
          'public-static-field',
          'public-instance-field',
          'public-static-method',
          'public-instance-method',
        ],
      },
    ],
    // Import ordering
    'import/order': [
      'error',
      {
        groups: [
          'builtin',
          'external',
          'internal',
          'parent',
          'sibling',
          'index',
          'object',
          'type',
        ],
        'newlines-between': 'always',
        alphabetize: {
          order: 'asc',
          caseInsensitive: true,
        },
      },
    ],
  },
};
```

### TypeScript Configuration

```json
// tsconfig.json
{
  "compilerOptions": {
    "module": "commonjs",
    "declaration": true,
    "removeComments": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "allowSyntheticDefaultImports": true,
    "target": "ES2021",
    "sourceMap": true,
    "outDir": "./dist",
    "baseUrl": "./",
    "incremental": true,
    "skipLibCheck": true,
    "strictNullChecks": false,
    "noImplicitAny": false,
    "strictBindCallApply": false,
    "forceConsistentCasingInFileNames": false,
    "noFallthroughCasesInSwitch": false,
    "esModuleInterop": true,
    "resolveJsonModule": true,
    "strict": false,
    "paths": {
      "@src/*": ["src/*"],
      "@schemas/*": ["src/schemas/*"],
      "@config/*": ["src/config/*"]
    }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "test", "**/*spec.ts"]
}
```

---

## 20. Best Practices Checklist

### Module Design
- ✅ Use `forRoot()` for dynamic modules
- ✅ Export only necessary providers
- ✅ Keep modules focused on single domain
- ✅ Import shared modules (Database, Logger) in forRoot()

### Layer Separation
- ✅ Controllers handle HTTP concerns only
- ✅ Services contain business logic
- ✅ DAOs handle database operations
- ✅ No business logic in DAOs
- ✅ No database queries in services (use DAOs)

### Code Organization
- ✅ Use kebab-case for file names
- ✅ Include layer suffix in file names
- ✅ Organize by feature, not by layer
- ✅ Keep related files together

### Database
- ✅ Extend BaseDAO for common operations
- ✅ Define indexes in schemas
- ✅ Use centralized collection names
- ✅ Add timestamps to schemas
- ✅ Use proper Mongoose types

### Validation
- ✅ Validate at DTO level
- ✅ Use class-validator decorators
- ✅ Validate nested objects
- ✅ Transform query parameters
- ✅ Enable global ValidationPipe

### Error Handling
- ✅ Use NestJS exceptions
- ✅ Log errors with stack traces
- ✅ Return consistent error format
- ✅ Re-throw HTTP exceptions
- ✅ Wrap unexpected errors

### Logging
- ✅ Use custom LoggerProvider
- ✅ Log important operations
- ✅ Use emojis for readability
- ✅ Include context in logs
- ✅ Log errors with stack traces

### Security
- ✅ Implement authentication guards
- ✅ Use API key for admin endpoints
- ✅ Validate environment variables
- ✅ Don't expose internal errors
- ✅ Use HTTPS in production

### Configuration
- ✅ Validate environment variables
- ✅ Use typed config objects
- ✅ Centralize config in config/
- ✅ Use ConfigModule.forRoot()
- ✅ Don't hardcode values

### Testing
- ✅ Write unit tests for services
- ✅ Write e2e tests for endpoints
- ✅ Mock dependencies
- ✅ Test error cases
- ✅ Aim for high coverage

### Code Quality
- ✅ Follow ESLint rules
- ✅ Use Prettier for formatting
- ✅ Order imports consistently
- ✅ Order class members consistently
- ✅ Use TypeScript strictly

### Documentation
- ✅ Document complex logic
- ✅ Add JSDoc comments for public APIs
- ✅ Keep README.md updated
- ✅ Document environment variables
- ✅ Explain architectural decisions

---

## Main Entry Point

### Application Bootstrap

```typescript
// src/main.ts
import { ValidationPipe, Logger } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app/app.module';

async function bootstrap() {
  const logger = new Logger('Bootstrap');

  const app = await NestFactory.create(AppModule, {
    logger: ['log', 'error', 'warn', 'debug', 'verbose'],
  });

  // Enable CORS
  app.enableCors({
    origin: [
      'https://your-frontend.com',
      'http://localhost:3000',
    ],
    credentials: true,
    methods: ['GET', 'HEAD', 'PUT', 'PATCH', 'POST', 'DELETE', 'OPTIONS'],
    allowedHeaders: [
      'Content-Type',
      'Authorization',
      'auth-token',
      'x-api-key',
    ],
  });

  // Global validation pipe
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: false,
      transform: true,
      transformOptions: {
        enableImplicitConversion: true,
      },
    }),
  );

  const port = process.env.PORT || 3000;
  await app.listen(port);

  logger.log(`🚀 Application running on: http://localhost:${port}`);
  logger.log(`📊 Environment: ${process.env.NODE_ENV || 'development'}`);
}

bootstrap();
```

---

## Summary

This document provides a comprehensive guide to building enterprise-grade NestJS applications following the patterns used in PlutoMoneyQuant. Key principles:

1. **Modular Architecture**: Feature-based modules with clear boundaries
2. **Layer Separation**: Controllers → Services → DAOs → Schemas
3. **Type Safety**: Leverage TypeScript and decorators
4. **SOLID Principles**: Single responsibility, dependency injection
5. **Consistent Patterns**: Naming, structure, error handling
6. **Code Quality**: ESLint, Prettier, testing
7. **Scalability**: Reusable patterns, clean architecture

Use this document as a reference when building new NestJS systems to ensure consistency, maintainability, and scalability.

---

**Version**: 1.0  
**Last Updated**: November 2025  
**Based on**: PlutoMoneyQuant System Architecture


