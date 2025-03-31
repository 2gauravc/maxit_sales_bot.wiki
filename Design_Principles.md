
#### About Design Principles

The purpose of Design Principles is to guide decision making during build. Design Principles provide high level guidance for decision making. 

####  A. Maxit Design Principles

**1. Fluidity and Structure**    
*Fixed predictable structure vs. Creative and open-ended thinking*
- Conversations must flow naturally, but anchor to structured thinking *via Analysis Blueprints* 
- User input is *sought conversationally - not through long forms* 
- Analysis outcomes will be saved in a *"loose structure"* (e.g. NoSQL DB)    

**2. Intuition Meets Rigour**     
*Fast dialogue vs. Structured Reasoning*
- Combine quick, intuitive exchange with deep, analytical thinking
- *via 2 modes - Run a framework* and *Normal Chat*

**3. Co-evolution of Thought**    
*One right answer vs. evolving thought together*
- AI and Human Intelligence (HI) work in concert—not sequentially, not in parallel, but in an intertwined, evolving loop 
- *via Shared Mental Workspace* - a persistent visual or semantic space (canvas, mindmap, doc) where ideas accumulate and evolve.
- *via Reflexive Reasoning* - The AI reflects input back with questions, implications, or alternatives. Not to solve, but to sharpen mutual understanding

**4. Segregation vs. Synthesis**     
*Walls of data privacy vs. integrated insights*
- Segregation ensures safety, privacy, and control. Synthesis enables richer insight by integrating across barriers 
- *via authentication control (login)*
- *via* *Metadata-based access control*: Tag vector entries with `bot_id`, `domain`, `tenant_id`, etc., and apply query filters accordingly
- *via* *Knowledge slicing with namespaces*: Organize content into logical partitions while keeping it physically co-located
- *via Bridge Bots / Cross-Domain Agents*: special-purpose bots with permission to synthesize insights across silos (e.g., combining supply chain data with financials)
- *via Explicit fusion queries*: Allow users to initiate queries that span multiple knowledge. Make cross-domain reasoning intentional instead of making it the default. The system reflects the fusion back to the user so they know it’s happening (“Synthesizing across: customer/ and finance/ namespaces”; “You're combining insights from _Customer Feedback_ and _Sales Data_.”
- *via User-scoped synthesis*: Enable synthesis only for users or roles with cross-domain privileges.
- *via Audit trails for knowledge blending*: Track how and when knowledge crosses boundaries

#### B. Design Must Have for all Synergistic Intelligence Bots!

**5. Multi-Modal Synergy**     
- Enable seamless switching across text, visuals, voice, and data—each used where it best supports cognition.    

**6. Purpose-Guided Reasoning**          
- Keep conversations oriented toward outcomes—whether exploration, decision, or insight.    

**7. Trust Through Transparency**     
- Expose reasoning paths, data sources, and knowledge boundaries. Let users know _what the system knows_—and more importantly, what it doesn’t

#### C. Well Architected 
The good architecture principles apply to all systems. Refer [AWS Well Architected Framework](https://aws.amazon.com/architecture/well-architected)

- **8. Operational Excellence**: Run and monitor systems effectively. Continuously improve operations through automation, observability, and learning from failures
- **9. Security**: Protect data, systems, and assets. Implement strong identity controls, encryption, and automated responses to security events
- **10. Reliability**: Ensure workloads perform as intended under all conditions. Design for failure, automatic recovery, and scalability
- **11. Performance Efficiency**: Use resources efficiently and scale to meet demands. Choose the right technologies and monitor for performance
- **12. Cost Optimization**: Avoid unnecessary costs. Use a consumption-based model, monitor usage, and optimize over time
- **13. Sustainability**: Minimize environmental impact. Select energy-efficient resources and optimize workloads for lower carbon usage.
